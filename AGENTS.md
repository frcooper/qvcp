# Agent directives (qvcp)

This repo is a small, copy/paste–driven toolkit:

- A userscript that right-click copies “best” HLS/DASH stream URLs.
- A Brave Shields scriptlet port of the same logic.
- A PowerShell helper that remuxes a copied URL to an MP4 via `ffmpeg`.

## Key files

- [video-stream-capture.user.js](video-stream-capture.user.js): Tampermonkey/Violentmonkey userscript (`@grant GM_setClipboard`, `GM_registerMenuCommand`).
- [brave-video-stream-capture.scriptlet.js](brave-video-stream-capture.scriptlet.js): Brave scriptlet variant (no GM_* APIs; clipboard fallbacks).
- [brave-scriptlet.md](brave-scriptlet.md): Brave installation / enablement steps.
- [qvcp.ps1](qvcp.ps1): PowerShell `qvcp` function wrapper around `ffmpeg`.
- [QvcpCommon.psm1](QvcpCommon.psm1): module shared by `qvcp.ps1` and `ytxa.ps1` — output root, cookies path, YouTube host/id matching, video extensions, and the `[[SourceURL|...]]` sigil.
- [ytxa.ps1](ytxa.ps1): PowerShell `ytxa` function that checks a tree of downloads for the SourceURL tag and for newer, higher-resolution versions on YouTube.
- [ytup.ps1](ytup.ps1): PowerShell `ytup` function that updates yt-dlp (winget) and the bgutil PO token provider (git checkout + plugin zip) together.

## Workflow

- No build system. Edit the `.js` / `.ps1` files directly. The PowerShell helper has a Pester suite (see **Tests** below); the userscripts do not.
- When changing stream selection logic, keep both JS implementations functionally aligned:
  - URL detection (`isHLS` / `isDASH`) and normalization (`absURL`).
  - Upgrade logic (`upgradeToBest`, `pickBestFromHLSMaster`, `pickBestFromMPD`).
  - Input modifier: `RAW_MODIFIER` is `ctrlKey`.

## Project-specific conventions

- Page-context instrumentation is core: both JS variants inject hooks for `fetch` and `XMLHttpRequest.open` and forward “seen” URLs via `window.postMessage`.
- UX must stay non-intrusive: do not block native context menus; use toast/prompt feedback.
- “Best” selection policy (keep consistent with [README.md](README.md)):
  - Prefer master playlist / MPD when present.
  - Codec preference order optimized for remux: `['h264','avc1','vp9','hvc1','hev1','av01']`.
  - Score variants primarily by resolution/bandwidth (see `PREFER_RESOLUTION`).
- State isolation: by default `BY_ORIGIN = true` buckets “last seen” per `location.origin`.

## PowerShell helper notes

- [qvcp.ps1](qvcp.ps1) defines a function (not a script entrypoint). Typical usage is to load it from your PowerShell profile so `qvcp` is available in every session. Example profile snippet:
  - `if (Test-Path 'C:\tools\qvcp\qvcp.ps1') { . 'C:\tools\qvcp\qvcp.ps1' }`
- **ffmpeg mode** (default): `qvcp "Label" "https://...m3u8"`
- **YouTube / yt-dlp mode** (`-Y` flag): `qvcp -Y "https://www.youtube.com/watch?v=..."` — yt-dlp must be on `PATH`. Supports multiple URLs: `qvcp -Y "url1" "url2" "url3"` (downloaded sequentially). Cookies (`--cookies`) are attached only to YouTube URLs (`Test-QvcpYouTubeUrl`, host list in the shared module).
- A non-zero yt-dlp exit does **not** abort the batch: the loop warns, records the URL and exit code, and one `throw` at the end lists every failure. yt-dlp exits 1 for a skipped fragment even though the file was written, so aborting on the first one forced a full re-run of the list. The hints in that message are scoped per symptom; keep it that way rather than asserting a single cause.
- Signed-in YouTube (cookies) can land on the `tv downgraded` client with only m3u8 formats ≤1080p (SABR restriction), while `-G` (no cookies) gets the full DASH ladder. The `-Y` failure hint points at `-G` for public videos; do not "fix" this by forcing a player client in the script.
- **Generic / yt-dlp mode** (`-G` flag, alias `-Generic`): same download path, but never sends cookies — runs yt-dlp with `--ignore-config --no-cookies --no-cookies-from-browser`. The cookies file is never resolved or validated in this mode. `-Y` and `-G` live in separate parameter sets, so PowerShell rejects both at once; do not add a manual guard.
- Only set the terminal title when `$Word` is bound. `$Word` belongs to the `FFmpeg` parameter set only, so `-Y` / `-G` must leave the title untouched.
- Output folder defaults to `X:\in\clips\YYYY-MM\`, overridable via `$env:QVCP_OUTPUT_ROOT` (the tests rely on this); `-OutDir` replaces the whole dated path for a single call, which is how `ytxa -Upgrade` downloads into a file's own folder. The file name is sanitized; preserve this behavior unless the repo explicitly changes it.
- Stream capture (ffmpeg) mode uses Streamlink when it resolves (`--http-no-ssl-verify`, `hls://` or `dash://` prefix, `best`) and streams straight into ffmpeg, which Streamlink starts as its player (`--player ffmpeg --player-args ... --player-no-close --player-verbose`) and feeds on stdin; ffmpeg writes the mp4 with `-c copy` and the metadata as the stream arrives, with no temp file. Success is judged by the mp4 existing and being non-empty, since Streamlink does not pass on ffmpeg's exit code. `PYTHONWARNINGS` is set to ignore urllib3's per-request "Unverified HTTPS request" warning for that call only, then restored.
- Keep `--stream-segmented-queue-deadline 30` (a factor of the playlist's target duration, not seconds; it replaces the deprecated `--hls-segment-queue-threshold`). At the default of 3, a few seconds' stall ends that playlist for good; with separate video and audio playlists the other one carries on, so the capture silently continues without video. Do not use `0`: that disables the check, so a stream that ends unannounced is not stopped by it.
- Do not turn this into a PowerShell pipe (`streamlink -O ... | ffmpeg -i - ...`): PowerShell kills a native command whose stdin it redirects when Ctrl+C stops the pipeline (`NativeCommandProcessor.StopProcessing` kills anything not run standalone), and a killed ffmpeg never writes the mp4 index, so the capture is unplayable. Run by Streamlink, neither process is redirected by PowerShell; Ctrl+C reaches both through the console, Streamlink closes ffmpeg's stdin, and ffmpeg finalizes. Keep `--player-no-close`: without it Streamlink terminates the player on exit, which on Windows is `TerminateProcess` and loses the file the same way.
- `--player-args` goes through Python `str.format` (for `{playerinput}`, which becomes `-`) and then `shlex.split` (POSIX). qvcp therefore single-quotes every ffmpeg argument (`'` as `'\''`, so Windows backslashes stay literal) and doubles `{` / `}`. The qvcp suite's Streamlink stub decodes them the same way and calls the ffmpeg stub with the result.
- Do not replace Streamlink with `ffmpeg -tls_verify 0` alone: ffmpeg 8+ verifies certificates by default, and the option reaches only the top-level open, not the HLS/DASH demuxer's nested playlist and segment requests (checked against ffmpeg 9.0.2, including same-host segments). yt-dlp is no way round it either: it hands live HLS to ffmpeg whatever `--downloader` says.
- Without Streamlink, or when it writes nothing, the plain `ffmpeg -tls_verify 0` path runs; a non-zero exit there with no Streamlink installed warns with the install hint.
- `ffmpeg` invocation uses `-c copy` and writes `title` / `comment` metadata.
- `yt-dlp` modes handle the filename automatically and run `--embed-metadata` (video title) plus two `--parse-metadata` rules that write the origin URL to both a `source` tag and `comment` as `[[SourceURL|%(webpage_url)s]]`. Keep both: `source` is for machines, `comment` for players that only show that field.
- Colons inside a `--parse-metadata` FROM half must stay escaped as `\:` — yt-dlp splits FROM:TO on the first unescaped colon.
- **Never pass `-movflags use_metadata_tags`.** It looks like the fix for mp4 dropping the non-standard `source` key, and `ffprobe` confirms the key is there — but it switches the mov muxer to the `mdta`/`keys` mechanism for every tag, so the standard `©nam`/`©cmt` atoms are never written and real players (VLC, WMP, Explorer) show nothing. There is a regression guard for this in the test suite; verify metadata changes by inspecting atoms, not with `ffprobe` alone.
- The `source` tag therefore survives only in mkv/webm. `comment` is the portable carrier, which is what the `[[SourceURL|...]]` sigil is for. It avoids ':' so the `--parse-metadata` rule needs no escaping, avoids '<>' so it survives being rendered as HTML, and uses '|' because that cannot appear unencoded in a URL.
- ffmpeg mode still writes the bare URL as `comment`, not the `[[SourceURL|...]]` form.
- yt-dlp runs its post-processors even on a file it reports as "already downloaded", so a re-run would remux every file just to re-embed metadata. Before each YouTube URL in `-Y` / `-G` mode, `qvcp` looks in the output folder for video files ending in `[<id>]`, and skips yt-dlp when every one of them already has a `[[SourceURL|...]]` comment naming that id (checked with `ffprobe`). Anything else — a non-YouTube URL, no match, no `ffprobe`, an untagged or mismatched copy — goes to yt-dlp as before. The matching is `Find-QvcpDownload` / `Test-QvcpSourceComment` from the shared module, so it agrees with ytxa's by construction.

## ytxa helper notes

- [ytxa.ps1](ytxa.ps1) is a separate dot-sourced function, not a mode of `qvcp`.

- `-Path` takes folders, files, and filespecs, several at once. Literal lookups (`Test-Path -LiteralPath`) run before the wildcard branch because `[` in a real file name is also a wildcard character; a filespec is matched recursively via `Get-ChildItem -Path <spec> -Recurse`, where a leaf wildcard acts as `-Include` at every level. The extension filter applies to folder scans and filespecs, not to a file named outright.
- Files are matched only by yt-dlp's bracketed `[<id>]` suffix. Do not loosen this to a bare 11-character match; titles contain such runs by chance.
- Resolution is compared as `min(width, height)` on both sides, which is how yt-dlp's `res` sort key works, so portrait video is not misreported.
- The yt-dlp query runs **without cookies** first, uses `-j` (no download), and batches ids per invocation. Ids whose error matches `$NEEDS_SIGN_IN` (age gate, private, members-only) get a second pass with the cookies file when it exists — `Invoke-YtDlpQuery` runs at most twice — and their rows are annotated so the caller knows the ladder came from a signed-in client. `-UseCookies` collapses this to a single signed-in pass. The cookies file is only mandatory under `-UseCookies`. Per-video `ERROR:` lines arrive on stderr; the function captures both streams with `2>&1` and maps the reason back to the row by id. The test stub emits an `ErrorRecord` on the output stream to mimic that, because `Write-Error` would become terminating under Pester's `$ErrorActionPreference`.
- `-Upgrade` re-downloads `Upgrade` rows through `qvcp` (resolved by `Get-Command` at runtime; the tests stub it). The old file is moved to `<path>.ytxa-old` before the download because yt-dlp refuses to overwrite, the replacement is located by `[id]` (title and container may differ), and only then is the old one removed; any failure restores it. `-Y` or `-G` is chosen by whether the cookies file exists.
- `-Upgrade` also writes the `[[SourceURL|...]]` comment into rows that are `OK` but `Missing` (the `Upgrade` rows get theirs from the download). The URL is derived from the filename id and written only when yt-dlp resolved that id and its `duration` agrees with ffprobe's `format=duration` within `$DURATION_TOLERANCE` (5 s); both durations live in side tables (`$fileMeta`, `$ytDurationById`), not on the rows. ffmpeg cannot edit tags in place, so it is a `-map 0 -c copy` remux into `<base>.ytxa-new.<ext>` (a name that no longer ends in `[id]`, so a concurrent scan ignores it); the comment is read back with ffprobe, the timestamps are copied over, and only then is the original swapped out — by the same move-aside / move-in / delete-aside sequence as the download, never by an overwriting `Move-Item -Force`, which deletes before it moves. An existing comment is kept behind the sigil. Success sets `SourceUrlStatus = 'Added'`; failure leaves the original, removes the temp file, and notes the reason. This is why `-Upgrade` requires `ffmpeg` on PATH.
- The function emits one object per file and writes its summary with `Write-Host`, which since PowerShell 5 lands on the information stream: `6>$null` silences it and the pipeline stays clean. Do not swap it for `Write-Information` on the assumption that `Write-Host` is unredirectable; that stopped being true in PS 4.
- `ffprobe` is called with `-i <file>`, which its own `-h` lists and which keeps a name starting with `-` from being read as an option. Do not "fix" it to a bare positional argument.
- [tests/ytxa.Tests.ps1](tests/ytxa.Tests.ps1) builds an empty placeholder tree in a temp folder and answers `ffprobe` from a per-file table keyed by leaf name (tags, dimensions, duration); `yt-dlp` answers from a per-id table of resolutions, reporting duration 100 unless `$YtxaDurations` overrides it. The `ffmpeg` stub writes its output file and registers it in the probe table with the comment it was given, so the read-back check sees it; `$YtxaFfmpegFails` / `$YtxaFfmpegDropsTag` drive the failure paths. The "ffmpeg not on PATH" test empties `$env:PATH` because a real ffmpeg may be installed alongside the stub.

## Shared module notes

- Anything `qvcp.ps1` and `ytxa.ps1` must agree on lives in [QvcpCommon.psm1](QvcpCommon.psm1): the output-root default, the cookies-file path, the YouTube host list, the `[<id>]` name and URL id patterns, the video extensions, and the sigil (`Format-QvcpSourceSigil` builds it — qvcp passes it yt-dlp's `%(webpage_url)s` template — and `Get-QvcpSourceUrl` / `Test-QvcpSourceComment` parse it). Add to the module rather than re-declaring a constant in either script.
- Both scripts run `Import-Module (Join-Path $PSScriptRoot 'QvcpCommon.psm1') -Force` at dot-source time, so the module must sit next to them; `-Force` makes a re-dot-source pick up edits. It is a module rather than a dot-sourced `.ps1` so its constants stay in module scope instead of landing in the user's session; only the `*-Qvcp*` functions are exported, all with approved verbs.
- Module functions resolve `ffprobe` the same way the scripts do, so the suites' global stub functions still intercept it. `Read-QvcpComment` keeps `-i <file>` as the last two arguments, which the ytxa stub relies on.
- Id comparison is case-sensitive (`-ceq`): YouTube ids are.

## ytup helper notes

- [ytup.ps1](ytup.ps1) runs three independent steps through a local `Step` helper that catches, warns, and records; the function throws once at the end. `Step` bodies run in a child scope, so they cannot assign to `ytup`'s variables — anything to hand back is *output* (see the release lookup), and the `$versions` hashtable is mutated by reference.
- winget's "modified portable package" refusal is detected by text and retried with `--force`; "No available upgrade found" is success, not failure. Native tool output is captured with `2>&1 | ForEach-Object { "$_" }` and echoed, so the user sees winget/git/deno as they run.
- The provider checkout and the plugin zip must come from the same release: both are taken from one GitHub `releases/latest` response, and `Get-YtupPluginVersion` reads `__version__` back out of the zip to confirm. `deno install` must run with `server\` as the working directory.
- [tests/ytup.Tests.ps1](tests/ytup.Tests.ps1) stubs `winget` / `git` / `deno` / `yt-dlp` and mocks `Invoke-RestMethod` / `Invoke-WebRequest` (the latter writes a real zip). `Get-YtupCalls` builds its result with a loop and `return , $out` because piping an array of argument arrays unrolls them.

## Tests

- [tests/QvcpCommon.Tests.ps1](tests/QvcpCommon.Tests.ps1) unit-tests the shared module's parsing rules and file lookup. [tests/qvcp.Tests.ps1](tests/qvcp.Tests.ps1), [tests/ytxa.Tests.ps1](tests/ytxa.Tests.ps1) and [tests/ytup.Tests.ps1](tests/ytup.Tests.ps1) are Pester 5+ suites covering the PowerShell helpers; run them with [tests/run-tests.ps1](tests/run-tests.ps1). CI: [.github/workflows/tests.yml](.github/workflows/tests.yml).
- The qvcp suite's `ffprobe` stub answers from `$QvcpTestProbeComments` (keyed by leaf name) and records into `$QvcpTestProbeCalls`, apart from `$QvcpTestCalls`, so yt-dlp call counts stay meaningful. `Reset-QvcpTestState` empties the month folder.
- The suites shadow `yt-dlp` / `ffmpeg` / `ffprobe` / `streamlink` / `winget` / `git` / `deno` with global stub **functions** (PowerShell resolves functions before applications) and assert on the recorded argument arrays — nothing is downloaded. Each file defines and removes its own stubs in `BeforeAll` / `AfterAll`, since the files run one after the other in the same session.
- The qvcp no-Streamlink tests remove the `streamlink` stub and empty `$env:PATH` (a real Streamlink may be installed), then restore both with `Add-QvcpStreamlinkStub` in `AfterEach`. Every other tool qvcp needs there is a stub function, so an empty PATH is safe.
- Stubs also record `$Host.UI.RawUI.WindowTitle` at call time, which is the only point where the title is observable from outside.
- `-Skip:` is evaluated during Pester discovery, so anything a skip condition depends on must be probed in `BeforeDiscovery`, not `BeforeAll`. Pester rejects a `BeforeEach` at the container root; each `Describe` calls `Reset-QvcpTestState` instead.
- `Remove-Item` on the `function:` drive ignores a scope qualifier: `Remove-Item function:global:x` silently removes nothing, so stub cleanup uses `function:x`. `Set-Item function:global:x` does honour it.
- Tests must not write to the real `X:\in\clips` or the user's Documents folder. Cookie-dependent tests skip based on whether `cookies.firefox-private.txt` already exists.
- The JS files have no test coverage; keep verifying those by hand in the browser.

## Docs/versioning

- If you change userscript behavior, update [README.md](README.md) and keep the userscript header `@version` in [video-stream-capture.user.js](video-stream-capture.user.js) consistent with the change.
- The userscript header's `@updateURL` / `@downloadURL` point at the raw file on `main`, and managers install an update only when `@version` increases, so every change to the script that should reach installed copies needs a version bump. The Brave scriptlet has no update mechanism.
