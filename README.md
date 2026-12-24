# Video Stream Capture (Right‑Click to Copy HLS/DASH)

Right‑click any playing `<video>` to copy a ready‑to‑run `qvcp` command for it: the page title as the label, the best stream variant (from HLS master or DASH MPD when available), and the page URL as `-SourceUrl`. Shift+right‑click copies just the stream URL; add Ctrl to either for the raw URL you targeted or last seen.

This userscript is hardened for real sites: keeps a master‑first strategy, prefers remux‑friendly codecs, instruments network calls from the page context (works under CSP/sandbox), runs in all frames, preserves query tokens, and never blocks native menus.

Looking for a Brave Shields scriptlet version? See [`brave-scriptlet.md`](brave-scriptlet.md).

## Install

- Firefox: Tampermonkey, Violentmonkey, or FireMonkey.
- Open [the raw script](https://raw.githubusercontent.com/frcooper/qvcp/main/video-stream-capture.user.js); the userscript manager offers to install it. Installed this way, or pasted in by hand, the manager checks the same URL for updates (the header's `@updateURL` / `@downloadURL`) and installs a new copy when `@version` goes up.
- A copy installed before 2.2.0 has no update URL, so replace it once by hand (paste over it in the manager's editor; don't add a second copy).
- No site permissions tuning needed due to `@match *://*/*`.
- Grants: `GM_setClipboard` (copy) and `GM_registerMenuCommand` (the menu entries below).

## Usage

- Right‑click on the playing video. A transparent player overlay on top of it is fine: the script finds the video under the pointer and keeps the player's own right‑click handler from swallowing the click.
  - Right‑click: copies `qvcp '<title>' '<best stream URL>' -SourceUrl '<page URL>'`, ready to paste into PowerShell. The title is the page title with a leading or trailing site‑name segment (`… - SiteName`) dropped; every part is single‑quoted, so commas and quotes in it are safe.
  - Shift+right‑click: copies just the best stream URL, for other tools. (Firefox never shows the page a Shift+right‑click, so the script reads it on mousedown.)
  - Add Ctrl to either: uses the raw URL you targeted or last seen, without upgrading to the best variant.
- Where the page still gets in the way, use a trigger the page can't intercept (these act on the largest video on the page):
  - Alt+Shift+Q copies the qvcp command; Alt+Shift+V copies the stream URL. Add Ctrl for the raw URL.
  - The userscript manager's menu (toolbar icon) has **Copy qvcp command**, **Copy best stream URL** and **Copy raw stream URL**. When the player sits in an iframe, the entries marked `(frame: host)` are the ones that saw its stream.
- A player in an iframe from another site can't read the page around it, so it asks the top frame (the script runs there too) for its title and URL. If no answer comes, it uses the frame's referrer, then the frame's own address.

Tip: You can paste the copied URL directly into tools or players. For downloads or remux:

```sh
ffmpeg -i "<copied-url>" -c copy output.mp4
```

For playback, VLC can open the same URL.

## PowerShell helper (`qvcp.ps1`)

`qvcp.ps1` wraps ffmpeg so you can archive the copied stream URL with one command. Add it to your PowerShell profile so the `qvcp` function is always available (e.g., `if (Test-Path 'C:\tools\qvcp\qvcp.ps1') { . 'C:\tools\qvcp\qvcp.ps1' }`). Keep `QvcpCommon.psm1` in the same folder: `qvcp.ps1` and `ytxa.ps1` both import it for the settings and parsing rules they share. It takes the clip label and the URL:

```pwsh
qvcp "Show • Episode 12" "https://example.com/path/to/master.m3u8?token=..."
```

- Quoting the URL is safest, but an unquoted one with a comma in it (signed CDN URLs such as `.../key=abc,end=123/...m3u8`) also works: PowerShell splits it into an array, and qvcp joins back any piece that doesn't start with `scheme://` onto the URL before it. This applies to `-G`/`-Y`/`-R` lists too.
- Saves into `X:\in\clips\YYYY-MM\` (auto-creates the month folder); `-OutDir <folder>` overrides that for one call.
- Sanitizes the label for filenames and appends `-1`, `-2`, … if a duplicate exists.
- Captures with Streamlink when it is on `PATH` (`winget install Streamlink.Streamlink`), streaming straight into `ffmpeg -c copy`, which writes the mp4 as the stream arrives (no temporary file). Stopping a live capture with Ctrl+C still produces a playable mp4.
- Waits out stalls: Streamlink drops a stream after 30 segment lengths without new data (about a minute with 2-second segments) instead of its default 3. When a site sends video and audio separately, a short video pause would otherwise leave the rest of the capture audio only. In exchange, a capture takes that much longer to stop by itself when the stream ends without saying so; Ctrl+C still stops it at once. This needs a Streamlink that has `--stream-segmented-queue-deadline` (8.6.3 does).
- TLS certificate verification is off: a stream host with a bad or incomplete certificate chain is not worth failing over. Streamlink is preferred for that reason, since ffmpeg 8+ verifies by default and its `-tls_verify 0` reaches only the URL it opens itself, not the playlists and segments it fetches afterwards. A stream with a bad certificate on those fails in ffmpeg with `Peer certificate failed verification`.
- Without Streamlink, or when Streamlink captures nothing, it runs `ffmpeg -tls_verify 0 -c copy` on the URL directly, so the stream is remuxed without re-encoding.
- Records the label as the `title` tag. The `comment` tag is the stream URL, or, with `-SourceUrl <page URL>`, the `[[SourceURL|<page URL>]]` sigil that `-G`/`-Y` downloads carry, so the file points back at a page that still works after the signed stream URL has expired. The userscript's right‑click command passes `-SourceUrl` for you.
- Temporarily sets the terminal title to the label to make long captures easy to identify.

### YouTube / yt-dlp mode (`-Y`)

Pass `-Y` to download with `yt-dlp` instead of ffmpeg. The title is not used in this mode — yt-dlp handles the filename automatically. `yt-dlp` must be on `PATH` or an error is thrown. The same date-stamped folder is used.

```pwsh
qvcp -Y "https://www.youtube.com/watch?v=..."
```

You can pass multiple URLs and they will be downloaded sequentially:

```pwsh
qvcp -Y "https://www.youtube.com/watch?v=abc" "https://www.youtube.com/watch?v=def"
```

Cookies are only attached to YouTube URLs; anything else in the list is fetched without them.

A URL that fails does not stop the batch: qvcp warns, moves on, and throws once at the end listing every URL that failed with its exit code. Note that yt-dlp exits 1 when it has to skip an unavailable fragment (common for the last fragment of a YouTube HLS stream) even though the file was written and a re-run reports it as already downloaded — the file is missing only that fragment.

When signed in, YouTube may SABR-restrict the clients yt-dlp uses for cookies, which shows up in the log as `Downloading tv downgraded player API JSON` and leaves only m3u8 formats capped at 1080p. For public videos, `-G` avoids cookies entirely and gets the full DASH ladder (up to 2160p), so prefer it unless the video actually needs your account.

Both yt-dlp modes run `--embed-metadata`, so the video's own title, artist, and description are written into the file, and the origin URL is recorded in `comment` as `[[SourceURL|<url>]]`:

```
TAG:title=4k JING SONG ...
TAG:artist=Cerberus_Fancam
TAG:comment=[[SourceURL|https://www.youtube.com/watch?v=SDD-DqtfQ1k]]
```

The URL is the per-video `webpage_url`, so playlist entries each get their own. A dedicated `source` tag is also requested; **mkv/webm keep it, mp4 silently drops it**, because mp4 has no slot for arbitrary keys. That is why the sigil in `comment` is the primary mechanism — `comment` is the one field every container and player supports.

The sigil is built to be trivially parseable: `|` cannot appear unencoded in a URL (RFC 3986), so a plain split works and no regex is required. It also contains no colon, which is why the `--parse-metadata` rule needs no escaping. Extract it with `[[SourceURL\|(.*?)]]`.

yt-dlp re-embeds metadata even into a file it reports as "already downloaded", which means a remux of the whole file (and a failure if a player still has it open). To avoid that, qvcp checks YouTube URLs first: if the output folder already holds the video (matched by its `[<id>]` suffix) and its comment already carries the sigil for that id, yt-dlp is not run for that URL and qvcp prints `Already downloaded and tagged, skipping`. An untagged or mismatched file still goes through yt-dlp so the tag gets written. The check needs `ffprobe` on `PATH`; without it, every URL goes to yt-dlp as before.

> **Do not add `-movflags use_metadata_tags` to rescue the `source` tag on mp4.** It does not add a key alongside the standard atoms — it switches the mov muxer to the `mdta`/`keys` mechanism for *every* tag, so `©nam` and `©cmt` disappear. `ffprobe` still reads the file fine, which makes this look like it works, but VLC, Windows Media Player, and Explorer show no metadata at all.

There is no metadata field for "origin URL" that is standard across containers — the nearest are ID3v2 `WOAS` (audio only), Dublin Core `dc:source` via XMP (which ffmpeg cannot write), and the iTunes `purl` atom (mp4 only).

### Generic / yt-dlp mode (`-G`)

Pass `-G` (alias `-Generic`) to download with `yt-dlp` while explicitly **not** sending any cookies. Use it for public videos, for non-YouTube sites, or whenever you would rather not tie the download to your signed-in account. Multiple URLs work the same way as with `-Y`.

```pwsh
qvcp -G "https://www.youtube.com/watch?v=..."
qvcp -G "https://example.com/a.mp4" "https://example.com/b.mp4"
```

`-G` runs yt-dlp with `--ignore-config --no-cookies --no-cookies-from-browser`, so neither the cookies file nor anything in your personal `yt-dlp.conf` can slip a session in. It also passes `--extractor-args generic:impersonate`, so on sites yt-dlp has no extractor for, the page request looks like a browser and gets past Cloudflare's anti-bot 403 (sites with their own extractor ignore it; it needs a yt-dlp with `curl_cffi`, which the standalone `yt-dlp.exe` includes). If the page then downloads but yt-dlp reports `Unsupported URL`, it can't find the video in the page: use the userscript's right-click command instead. Because `--ignore-config` also discards your own format and output-template preferences, `-G` downloads use yt-dlp's defaults.

`-Y` and `-G` are mutually exclusive — passing both is a parameter-binding error. If a `-G` download fails on a YouTube sign-in wall, retry it with `-Y`. Plain `-Y` only attaches the saved cookies file to YouTube URLs.

For Reddit or another site that requires a browser session, open the site in Firefox, complete any challenge or sign-in, then use:

```pwsh
qvcp -R "https://v.redd.it/taxq7iaf7txh1"
```

`-CookiesFromBrowser` accepts yt-dlp's browser selector (including `browser:profile`) and explicitly uses that browser session for every URL in the call, including YouTube, instead of the saved YouTube cookies file. It ignores personal yt-dlp configuration. It is available with `-Y` and `-R`; `-G` always stays cookie-free. The Reddit preset `-R` defaults to Firefox cookies; use `-R -CookiesFromBrowser firefox:profile` to select another profile or browser. `-Y`, `-G`, and `-R` are mutually exclusive. Reddit may report “Account authentication is required” when its automated-request challenge blocks metadata access, even for public posts; updating yt-dlp alone may not resolve that. Browser cookies are an option to try, not a guarantee that Reddit will accept the request.

### Output folder

The output root defaults to `X:\in\clips` and the month folder is appended automatically. Set `QVCP_OUTPUT_ROOT` to redirect it (the test suite uses this to keep out of your real clips folder):

```pwsh
$env:QVCP_OUTPUT_ROOT = 'D:\clips'
```

Drop the copied HLS/DASH URL straight into `qvcp` to build an `mp4` that’s ready for VLC, editing, or archival.

### Auditing what you already have (`ytxa.ps1`)

`ytxa.ps1` defines `ytxa`, which walks a tree of yt-dlp downloads and reports, per file, whether the `[[SourceURL|...]]` comment is present and whether YouTube now offers a higher resolution than the file has. Dot-source it from your profile alongside `qvcp.ps1`; it needs `ffprobe` on `PATH`, plus `yt-dlp` unless you skip the resolution check.

```pwsh
ytxa                                        # the qvcp output root
ytxa D:\clips                               # any tree
ytxa '.\Some Clip [LY5YF8LgHy0].mp4'        # one file
ytxa D:\clips\*Girls* *.mkv                 # filespecs, matched recursively
ytxa -MissingSourceUrl -NoResolutionCheck   # offline: files whose id is only in the name
ytxa | Where-Object ResStatus -eq Upgrade | Select-Object Path, Res, BestRes
ytxa D:\clips\2026-07 -Upgrade             # re-download the upgradable ones in place, tag the rest
```

Each path may be a folder (scanned recursively), a single file, or a filespec; a filespec is matched recursively below its folder part, so `D:\clips\*.mkv` finds every mkv under `D:\clips`. Several paths can be given and each file is reported once.

Folder scans and filespecs pick up video files (`mp4`, `mkv`, `webm`, `mov`, `m4v`) named in yt-dlp's default `Title [<id>].<ext>` form — the extension filter keeps `*Girls*` from pulling in `.description` sidecars, which carry the same suffix. A file named outright is taken as-is, whatever its extension, and ffprobe decides. Only the bracketed id form counts — an 11-character id can appear by accident in any title, so a bare match would be mostly noise.

One object per file is emitted, so the result can be filtered, sorted, or exported:

| Field | Meaning |
| --- | --- |
| `Id` | The id from the filename. |
| `SourceUrl`, `SourceUrlStatus` | The URL inside the comment sigil; `OK` when it names the same id, `Mismatch` when it names a different one, `Missing` when there is no sigil (a comment without the `[[SourceURL\|...]]` wrapper still counts as missing), `Added` when `-Upgrade` has just written one. mkv's upper-case `COMMENT` tag is read too. |
| `Res`, `BestRes`, `ResStatus` | The file's resolution and the best YouTube offers now, measured as yt-dlp ranks it — the smaller of width and height, so a 1080×1920 portrait file is `1080`. `Upgrade` when `BestRes` is larger, `OK` otherwise, `Unavailable` when yt-dlp could not resolve the id (the reason lands in `Note`), `Skipped` under `-NoResolutionCheck`, `NoVideo` when ffprobe could not read the file. |

**`-Upgrade`** acts on the result: every file marked `Upgrade` is re-downloaded through `qvcp` into its *own* folder (`-Y` when the cookies file exists, `-G` otherwise), so an old clip in `2026-07` is replaced in `2026-07`, not copied into this month. The old file is moved aside first — yt-dlp refuses to overwrite a same-named file — and deleted only once a new file carrying the same `[id]` has appeared; if the download fails the old file is put back and the row is marked `UpgradeStatus: Failed` with the reason in `Note`. Success sets `UpgradeStatus: Upgraded` and `NewPath` (the title or container may have changed upstream). `qvcp` must be loaded in the session, and `-NoResolutionCheck` is refused since there would be nothing to act on.

`-Upgrade` also repairs the files it does *not* re-download: one that is already the best resolution (`ResStatus: OK`) but has no `[[SourceURL|...]]` comment gets one, derived from its filename id. Since a bracketed id in a title is only a strong hint, the tag is written only once yt-dlp has resolved that id **and** the duration it reports agrees with the file's (within 5 s) — a live stream with no duration, or a file that is plainly a different length, is left alone with the reason in `Note`. A re-downloaded file gets its tag from yt-dlp anyway, `Mismatch` rows are left for you to judge, and `Unavailable` ones cannot be confirmed. The write is an `ffmpeg -c copy` remux into a `*.ytxa-new.<ext>` sibling — every stream and every other tag is carried over, any comment already there is kept behind the sigil, and the file's timestamps are preserved — which replaces the original only after the comment has been read back out of it. On success the row reads `SourceUrlStatus: Added` and the summary counts it under `SourceAdded`; on failure the original is untouched. `ffmpeg` must therefore be on `PATH` for `-Upgrade`.

The resolution check queries **without cookies** first, one `yt-dlp -j` call per `-BatchSize` (20) ids and nothing is downloaded. That is deliberate: signed-in clients are SABR-restricted and under-report the ladder (see above), so the anonymous answer is the honest "best available". Ids that YouTube refuses without a sign-in ("Sign in to confirm your age", private, members-only) are then retried with the qvcp cookies file if it exists; rows resolved that way carry `Note: resolved with cookies; the ladder may be under-reported`. Pass `-UseCookies` to skip the anonymous pass and query everything signed-in. Untagged files are checked by their filename id, which is what makes `-MissingSourceUrl` useful without `-NoResolutionCheck`: it tells you both that the tag is absent and whether the file is worth re-downloading. A one-line summary goes to the information stream (`6>$null` to silence it), not the pipeline.

### Keeping the toolchain current (`ytup.ps1`)

`ytup.ps1` defines `ytup`, which updates everything the two tools above depend on, in one go:

1. **yt-dlp** via `winget upgrade --id yt-dlp.yt-dlp.nightly`. A copy that has since self-updated with `yt-dlp -U` fails winget's modified-file check; `ytup` spots that and retries with `--force`.
2. **PO token provider** — the latest [bgutil-ytdlp-pot-provider](https://github.com/Brainicism/bgutil-ytdlp-pot-provider) release tag is checked out under `~\bgutil-ytdlp-pot-provider` (cloned on first run) and its Deno dependencies installed. That folder is the plugin's default `server_home`, so yt-dlp finds it with no extra arguments.
3. **Provider plugin** — the matching plugin zip from the same release replaces `%APPDATA%\yt-dlp\plugins\bgutil-ytdlp-pot-provider.zip`.

```pwsh
ytup                              # everything
ytup -SkipProvider                # yt-dlp only
```

A failing step does not stop the others; one error at the end lists what failed, and a version table shows where things ended up. The provider's two halves are versioned together — `ytup` reads the version back out of the downloaded zip and warns if it disagrees with the release tag.

Why a PO token provider at all: YouTube's web clients now require a proof-of-origin token for their HTTPS formats. Without one, a signed-in query for an age-gated video collapses to a single 360p format; with the provider, yt-dlp mints the token itself (via Deno, on demand, cached for six hours) and the full ladder comes back. Requires `git` and `deno` on `PATH`; Deno arrives as a winget dependency of yt-dlp.

### Tests

The PowerShell helpers have a [Pester](https://pester.dev) suite in [tests/](tests/). It stubs out `yt-dlp` / `ffmpeg` / `ffprobe` / `streamlink` / `winget` / `git` / `deno` and asserts on the argument lists, so nothing is downloaded, installed, or written outside a temp folder.

```pwsh
./tests/run-tests.ps1
```

Requires Pester 5+ (`Install-Module Pester -MinimumVersion 5.0.0 -Scope CurrentUser -Force -SkipPublisherCheck`). The suite also runs on Windows in CI via [.github/workflows/tests.yml](.github/workflows/tests.yml).

## How it decides “best”

- HLS: If a master playlist (`.m3u8` with `#EXT-X-STREAM-INF`) is found, the script picks the highest‑scoring variant by resolution and bandwidth, with a codec preference order tuned for easy remux: `h264/avc1` > `vp9` > `hvc1/hev1` > `av01`. If that variant takes its audio from a separate playlist (an `#EXT-X-MEDIA:TYPE=AUDIO` group with a `URI`), the master URL is copied instead, because the variant alone has no sound; `qvcp`/Streamlink then picks the best variant and muxes the audio in.
- DASH: If an MPD is present, the script scores video representations similarly and returns the MPD URL (players and tools select optimal segments).
- Raw mode (Ctrl): bypasses upgrading and copies the exact URL seen.

## Features

- Master‑first logic with smart upgrade to the best variant
- Codec order optimized for remux with ffmpeg/VLC
- Page‑context instrumentation of fetch/XHR (reliable under CSP and sandboxing)
- Works in all frames (top page and iframes)
- Preserves query strings and auth tokens when copying
- Non‑intrusive: never blocks native context menus
- Runs at `document-start` so it catches early requests

## Compatibility & limitations

- Targets HLS (`.m3u8`) and DASH (`.mpd`) URLs.
- Clipboard write uses `GM_setClipboard` when available, with a fallback to the standard Clipboard API.
- Matching is site‑wide via `*://*/*`; you can narrow it in the userscript header if desired.

## Permissions

- `@match *://*/*`
- `@grant GM_setClipboard`

That’s it—no additional permissions are needed.
