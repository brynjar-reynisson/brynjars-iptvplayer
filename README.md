# Everzap: free IPTV player for Windows

Everzap is a free, open-source IPTV player for Windows. Give it the M3U or Xtream playlist URL
from your IPTV provider and watch live channels, movies and series in one window. When a stream
drops, Everzap reconnects by itself and keeps trying until you pick something else.

**[Download Everzap for Windows (zip)](https://github.com/brynjar-reynisson/everzap/releases/latest/download/iptv-player.zip)**,
or see [all releases](https://github.com/brynjar-reynisson/everzap/releases) and the
[website](https://brynjar-reynisson.github.io/everzap/).

![Live channels by country, playing in the same window](docs/screenshots/live.png)

- **Live TV by country**, with groups, favorites, a filter box and a programme guide (EPG).
- **Automatic reconnect** when a stream drops, and patient retries for channels that are off the air.
- **Recording**: press R, or schedule recordings that run even when the app is closed.
- **Movies and series**: search, resume where you stopped, skip intro, next episode.
- **Subtitles**: built-in tracks, or import your own `.srt` files with automatic sync.
- **Watch on your phone**: share the playing live channel to a phone's browser.
- **MKV export** of recordings, movies and episodes, without re-encoding.
- No ads, no account, MIT licence. Written in Rust, playing through libmpv.

Everzap is only a player. It comes with no channels or playlists: you need your own provider.

![Recordings: play, resume or delete what was recorded](docs/screenshots/recordings.png)

*The screenshots use made-up countries and channels. Video: "Sintel" trailer, © Blender Foundation | durian.blender.org, licensed
[CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).*

## Install

1. [Download the zip](https://github.com/brynjar-reynisson/everzap/releases/latest/download/iptv-player.zip)
   and unzip it into a folder of your own, such as `Documents\Everzap`. Your settings are stored there.
2. Start `iptv-player.exe` (the file keeps the app's first name). It is not code-signed, so Windows
   may show a warning about an unknown publisher the first time.
3. Paste the playlist URL from your provider and press Enter.

To update, replace `iptv-player.exe` and `libmpv-2.dll` in that folder.

Optional: put `ffmpeg.exe` beside `iptv-player.exe` or on the PATH for MKV export and phone sharing.

## Configuration

The first start creates `config.toml` beside the exe (or in the data dir, see
below) with the default values (the text of `config.example.toml`), and a dialog asks for
your provider's M3U URL: paste it and press Enter (or **Save**). **Quit** closes
the app, since there is nothing to play without it (a cached playlist is ignored until a URL is saved). The dialog appears whenever `playlist_url`
is empty (or still the example address), and the URL is written into `config.toml`, which
keeps the rest of the file as it is. You can also edit the file by hand. `config.toml`
holds your credentials. It is gitignored, so never commit it. With `--playlist-file`
no `config.toml` is created and no dialog appears.

- `user_agent = "..."` (written with the default value) sets the User-Agent sent with the
  playlist download and every stream request. If it is missing or empty, the app sends
  `VLC/3.0.20 LibVLC/3.0.20`. Some providers block requests that have no known
  player User-Agent. If a refresh fails with "server returned HTTP 454 (blocked?
  check user_agent in config.toml)", try another value.
- Optional: `top_countries = "Iceland, United Kingdom"` lists those live countries first, in that
  order (comma-separated). The rest are alphabetical, with "Other" last. Applies after
  the next refresh (F5) or restart. The old single `top_country` key still works.
- Optional: `theme = "standard"` switches from the default black look (black background, white
  text) to the plain dark look. Applies after a restart. Read by `iptv::theme::load`, so it
  also works before a playlist URL is set.
- The first download can take a long time while the provider generates the file.
- A changed `user_agent` applies to the next refresh (F5). Streams pick it up after
  a restart.

### Data directory

`config.toml`, `cache/` (parsed playlist), `favorites.json`, `positions.json` (resume points), `recent-series.json` (last 10 series watched), `schedules.json` (scheduled recordings), `recorder.log` (what the scheduled recorder did), `recordings/` (recorded `.ts` files), `last-view.json` (where you left off: the next start plays that live channel, or selects that episode without playing), `episode-titles.json` (cached episode titles), `intros.json` (intro fingerprints per show, for Skip intro) and `settings.json` (hidden
groups, subtitle choices, autoplay) live in the data directory. The app looks for it in this order:
`--data-dir <path>`, then the `IPTV_DATA_DIR` environment variable, then the exe's folder.

## Using it

- **Help:** the **?** button at the right of the top bar (or **F1**, or **?** when not typing)
  opens a card listing the keyboard shortcuts per screen (Keys tab) and the configuration
  options, flags and data folder (Settings tab). Playback continues underneath. **Tab** / **Shift+Tab** switch between the tabs. **Esc**, **F1**,
  **?** or a click outside close it.
- Tabs: **Live** (countries A-Z, then channels), **Favorites**, **Movies**, **Series**
  (show, then seasons, then episodes).
- Click or press **Enter** to play the selected entry. **Enter** or double-click on the
  playing row goes full screen. **Enter** or double-clicking the video toggles full screen
  (back to the previous window layout).
- **Up/Down** move the selection. While live TV plays, they also switch channel after a
  short pause (300 ms), so holding the key opens only one stream.
- Live TV: **Right** works like Enter on the channel list (plays the selected channel). **Left**
  moves the keyboard to the country list (outlined); Up/Down then walk the rows, and **Right**
  or **Enter** go back into the channels and play the first one. **Esc** also leaves the country
  list. The selected country is opened to show its groups (Sport, Kids, News, ...) indented
  under it. The country row lists the channels the provider puts directly under the country
  (all its channels if every one is in a group); a group row lists just that group. The
  filter box on the country row searches all of the country's channels, groups included.
- Programme guide (EPG): on the Live tab, a panel under the video lists what is on now and
  next for the selected channel (times in your local time, a progress percentage for the
  running programme, descriptions for the running and next one). It needs an Xtream-style
  playlist URL (`get.php?username=..&password=..` or `/live/<user>/<pass>/<id>`): at start the
  app downloads the provider's XMLTV guide and the stream-to-guide-channel list, and asks
  `get_short_epg` for each channel you select. The richer of the two answers is shown, and the
  panel's last line names the source. Many channels have no guide data at all.
- **F** toggles a favorite. **Space** pauses. **M** (or the speaker button next to play/pause) mutes the local sound only: recording and sharing keep the audio. The **[ ]** button at the video's
  bottom right (or **F11** / **Alt+Enter**) makes the player fill the whole screen, without
  the channel list. **Esc** goes back to how it was before. In full screen the mouse cursor hides after 3 seconds without movement and returns as soon as you move it. The channel or episode title at the top left and the buttons at the bottom right also hide after 5 seconds in full screen (the next-episode offer stays), and show again when you move the mouse or switch channel. Otherwise **Esc** leaves the filter box, or stops
  playback and leaves the player view. **F5** refreshes the playlist.
  Episodes are titled "Show  ·  S01E02 - Episode title" when the title is known.
- **Ctrl+F** or **/** focuses the channel filter (on Movies/Series, the search box).
- A play/pause button sits left of the full-screen button and shows the action a click
  performs (**Space** does the same).
- For movies and episodes, moving the mouse over the video or pressing a key shows a seek
  bar below the video for 3 seconds: the played and total time with a dot at the current
  position, and a small preview frame of the video above the mouse (or above the dot after
  an arrow-key step). Click or drag on the bar to jump (the jump happens when you let go),
  or press **Left**/**Right** to step 10 seconds back/forward. Previews use a second
  connection to the provider, opened when you first hover the bar; if the provider refuses
  it, the bar works without previews.
- Movies and episodes have a **CC** button (left of play/pause) that picks the subtitles while
  playback continues (also the **C** key; Up/Down + Enter or a click choose, Esc closes). **Z** / **X** move imported subtitles 0.1 s earlier / later. For series the choice is remembered per show and matched in later
  episodes (by language); stored in `settings.json`.
- Import subtitles (`.srt` files you already have, played with the stream; nothing is embedded or
  re-encoded). Open a show in the Series tab and press **Import subtitles...** in the open
  show's header row (in the Movies tab it sits under the result note). Pick **files** or a
  **folder**. A file is matched to an episode by the season/episode in its name:
  `Example.Show.S02E06.en.srt`, `example show s02e06.srt` and `Example Show 2x06.srt` all mean
  season 2, episode 6, and the file is attached to every entry of that episode (movies take the
  first file you pick). One single file without an episode in its name goes to the selected
  (else the playing) episode of the open show. The language comes from the name when it is the
  last word before `.srt` (`.en.`, `.da.`, `English`, optionally followed by `forced`, `sdh`, `hi`
  or `cc`) or is asked once for the files that have none. The result message lists files that matched no episode and
  duplicates. Imported tracks appear in the **CC** menu as `<Language> (imported)`; the choice
  is remembered per show like the built-in tracks.
  - Automatic sync: the file's timing is compared with an embedded subtitle track of the video
    (the reference), so it needs one. For the first couple of minutes the imported subtitles play
    unshifted; once enough lines have been seen the offset is found and applied silently, with a
    notice such as `Subtitles shifted -3.0 s (automatic)`. If no safe match is found the notice
    says to adjust by hand. It never overrides a change you made by hand.
  - **Z** / **X** move the subtitles 0.1 s earlier / later; the value is saved per file and used
    next time.
  - The **x** at the end of an imported row in the CC menu removes that imported subtitle (the
    file copy is deleted).
  - Limits: `.srt` only, UTF-8 or Windows-1252, at most 2 MiB per file and 2000 imported files.
    Files are copied to `subtitles/` in the data directory (index `subtitles.json`).
  - Export (movie to `.mkv`) does not embed imported subtitles; add them to the exported file with
    the project skill `.claude/skills/add-subtitles`.
- Next episode: during the closing credits of an episode a **Next episode in 8** button
  appears at the video's bottom right and counts down; at 0 the next episode starts (the
  last episode of a season continues with the next season). A click on it plays it now
  (also **Enter** in the full player view or full screen; in the list view Enter keeps its
  usual meaning); **Esc** or **Cancel** keeps watching (no offer again for that episode).
  The countdown waits while the video is paused, buffering or reconnecting. The credits
  are found by looking ahead at the last 8 minutes over the preview connection; if real
  scenes follow the credits (or the check is not possible), the next episode starts only
  when the file ends. The next episode always starts at 0 (its saved resume point, if any, is
  dropped); the **>>** button below keeps resuming. Turn it off with `"autoplay_next": false` in `settings.json`.
  Movies, live TV and unsorted episodes are not affected.
- A **>>** button (left of **CC**, also **Shift+Right**) skips to the next episode at any time
  while an episode with a next one plays, whether autoplay is on or not. The skipped episode
  keeps its place, so you can resume it later. It is hidden on the last episode and when the
  video panel is too narrow.
- Skip intro: while a series episode plays its title sequence, a **Skip intro** button appears
  at the video's bottom right (above the Next-episode offer if both show). A click jumps to the
  first scene after the intro (also **Enter** in the full player view or full screen; in the
  list view Enter keeps its usual meaning); **Esc** or **Cancel** hides it for that episode. The
  intro is found by comparing small frames of the episode's first 4 minutes with another
  episode of the same show (the next one, else the previous one), over up to 4 extra provider
  connections in parallel while it scans, opened right after the episode starts. The first time
  for a show both episodes are scanned (about 30 s, so the button can come a little late); the
  intro part is kept per show in `intros.json`, so later episodes only scan themselves (about
  15 s). Shows without a repeating intro, a failed scan or refused connections just give no
  button. Movies, live TV, unsorted episodes and episodes resumed after their first 4 minutes
  are never scanned.
- Episode titles: when you open a show, titles (`S01E02 - Title`) are looked up on TVmaze
  (needs internet; only the show name is sent) and cached in `episode-titles.json` beside the
  other data files (kept 30 days; not-found results 1 day). Obscure or Nordic shows may not be
  found; those rows just show `S01E02`. Pressing Refresh (F5) also retries shows whose lookup
  failed or found nothing.
- Movies and episodes resume where you stopped (closing the app, stopping, or picking
  something else). Positions are saved every 15 s in `positions.json`. Anything watched to
  within the last minute (or 95 %) counts as finished and starts over, as does anything
  stopped in the first 15 s. Live channels are never remembered.
- Recently watched series: under an empty Series search box the last 10 series you started are
  listed, newest first (stored in `recent-series.json`; the list goes away while you type).
  Click or **Enter** (Up/Down move) opens that show on the episode you were at, without playing it.
  The button right of the tabs, with a play triangle and the most recent show's name (also
  **Shift+P**, not while typing), opens that show and plays: the episode you left, resumed where
  you stopped, or the next one when that episode had reached its credits (or finished) and there
  is a next one. Exiting the player leaves you in the show's episode list. Credits are only
  detected while `autoplay_next` is on.
- Recording live channels: while a live channel plays, **R** or the red button at the video's
  bottom right records it (the button turns into a white stop square; **R** again stops). A red
  "REC 0:42:10  1.2 GB" badge shows at the top right. It records the stream you are watching (no
  second connection) into `recordings/` in the data directory as `Channel - 2026-10-23 20-30.ts`
  (a reconnect starts `... - part 2.ts`). It stops by itself after 3 hours, when less than 10 GB
  of disk space is left (and does not start below that), on **Esc**, when you switch channel, and
  when the app closes. Pause is off while recording (a paused player would stop reading the
  stream). The **Recordings** tab lists the files (newest first, length, size): Enter or a click
  plays one (resumes where you stopped), **Delete** (or the Delete button, or the red
  x at the end of a row, which needs no selecting first) asks, then Enter deletes and Esc keeps it. Files are plain MPEG-TS; other players open them too.
  **Export** (plain text left of the x) saves a recording as an `.mkv` for Plex or other players: a
  dialog asks for the folder (starts in the one used last, else Downloads; "Change folder" opens a
  folder tree: click a name to select it, the triangle or Right/Left to expand and collapse, Select to use it) and the file name, asks before replacing a file, and refuses while the
  recording is still being written or the disk is nearly full. The video and sound are copied, not
  re-encoded, so it is fast; progress and Cancel show under the file count, and a popup tells
  when it is done. One export runs at a time. It needs `ffmpeg.exe` beside `iptv-player.exe` or on the PATH.
- Export a movie or episode (to watch on another device): while a movie or episode is playing, the
  **Export** button (a down arrow onto a tray) appears in the player controls, left of "CC" (and of
  ">>" when it shows). It opens the same dialog as above (folder, file name) and copies the stream
  into an `.mkv` with ffmpeg, without re-encoding: video, sound and any subtitle tracks the movie
  has. It reads the movie from the provider a second time, so the provider's one-connection limit
  applies: the playing stream may stutter or reconnect while it runs (the same as for scheduled
  recordings). Progress and Cancel show over the video while it runs.
  To add a subtitle file (`.srt`) the movie lacks, use the project skill `.claude/skills/add-subtitles`
  in Claude Code (it counts the tracks, tags the language, can make the new track the default, measures a
  constant timing offset against a subtitle track already in the movie, checks the result and replaces the
  original only when you agree), or run ffmpeg yourself; nothing is re-encoded. Example with an imaginary movie whose file has two subtitle tracks already (so the
  new one is subtitle number 2; use 0 when it has none, and `ffprobe -show_streams` to count):

  ```
  ffmpeg -i "D:\Exports\Example Movie (1990).mkv" -sub_charenc UTF-8 -i "D:\Subs\Example.Movie.1990.en.srt" ^
    -map 0 -map 1:0 -c copy -metadata:s:s:2 language=eng -metadata:s:s:2 title=English ^
    "D:\Exports\Example Movie (1990) - English subs.mkv"
  ```

  If the lines drift from the picture (the subtitle is timed for another cut), add `-itsoffset <seconds>`
  (negative = earlier) before the `.srt` input.
- Scheduled recordings (e.g. a football show on Sundays 18:30-19:45): the **Schedules** button
  on the Recordings tab. The channel comes from a dropdown (the channel selected or playing in
  the Live tab, the channels of your schedules, your live favorites); for any other channel select
  it in the Live tab first and press "Use selected channel". Pick the weekdays, type the start and end time (local time; an end before the start means the next
  day, at most 12 hours) and press "Add schedule". Each schedule becomes a Windows Task Scheduler
  task (folder "IPTV Player", the app's first name) that runs `iptv-player.exe --record <id>` at the start time. That
  needs no window and no running app: it keeps recording when you close the app, wakes the
  computer from sleep and keeps it awake while recording, and if the start was missed (computer
  off) but you log in before the end it records the rest of the window. It only runs while you are
  logged in. The recorder copies the channel's raw stream, reconnecting when the stream drops, and stops at
  the end time or when less than 10 GB of disk is left. A scheduled recording always ends up as
  **one file**, named after its window (`Channel - 2026-10-25 18-30.ts`): the app and the recorder
  write temporary pieces (hidden from the list) and the recorder joins them when the window is
  over (the app does it too if no recorder ran; pieces left behind by a crash are joined the next
  time the app or a recorder starts). Where the connection was lost for 2 seconds or more, and
  `ffmpeg` is installed (next to `iptv-player.exe` or on the PATH), a 2-second title card
  "Connection was lost for 12 seconds" (or "1:12 minutes") is put in the file at that spot, made
  to match the stream's video and sound; the recording itself is not re-encoded. Without ffmpeg,
  or if a card cannot be made, the pieces are just glued together with no card; then the shown
  length of a recording that was handed over between the app and the recorder can be wrong (hours
  too long), because their timestamps differ. With ffmpeg the join makes them continuous. Shorter gaps get no card.
  Many providers allow only one connection per account (a second one makes the provider cut the
  first, over and over), so only one of "the app" and "the recorder" ever holds it: if the app is
  open and playing when a window opens (it claims the recording up to 45 seconds before, so the
  recorder never connects at the first second), and it is the scheduled channel, the app records it itself (badge
  "REC (scheduled)") and the background recorder stands by; if you close the app or press Esc, the
  recorder takes over within a couple of seconds. If the app is playing anything else (another
  channel or a movie), it switches to the scheduled channel and shows a popup saying so; during the
  window anything you start is changed to the scheduled channel the same way. Playing your
  recorded files is not affected. R and Space do not stop a scheduled recording (Esc leaves it to
  the recorder). If the app is open but idle, the recorder records alone and a channel you start
  playing is changed to the scheduled one. Turn off/delete a
  schedule with its buttons. What happened is in `recorder.log` in the data directory (never the
  stream URL). Add your own padding to the times (a show often overruns its advertised end). If
  you move the app folder, start it once: it re-creates the tasks for the new path. HLS
  (`.m3u8`) channels cannot be scheduled. Schedules are stored in `schedules.json`.
- Movies/Series: results update as you type. The **Groups** menu hides whole groups
  from the results.
- The status overlay shows what is happening while a stream is not playing:
  - "Buffering…"
  - "Reconnecting… (attempt N)" for network drops (retries after 0.5 s, 1 s, 2 s,
    then every 3 s).
  - "Account rejected or too many connections" for HTTP 401/403/458/459 and
    connection-limit replies (retries after 3 s, 6 s, 12 s, then every 15 s).
  - "Channel unavailable (off-air?)" for 404/407/410, which is typical for event
    channels between events (retries after 3 s, 6 s, then every 10 s).

  It never gives up on its own.
- A refresh that would shrink the playlist to less than half its cached size is
  refused. A "Force refresh" button overrides that.

## Watching on your phone

Press **S** (or the **Share** button at the bottom right of a playing live channel) to serve that
channel to a phone or tablet browser (the button's tooltip reads "Share to another device"). The app copies a link to the clipboard; open it on the phone and the
page plays the channel (a delay of 6-10 seconds is normal). Press S again, Esc, or close the app to
stop; nothing stays behind (no ffmpeg, no open port, no video files).

- **No second connection.** Many providers allow only one connection per account, so sharing
  does not open one. It copies the stream the player already receives (through a local
  ffmpeg that cuts it into small HLS pieces, without re-encoding) and a tiny web server on
  `127.0.0.1:8480` hands those out. The pieces are kept in `share/` in the data directory
  (only the last eight, deleted when sharing stops).
- **Setup.** The server only listens on this PC. Route your own name to `localhost:8480` with a
  reverse proxy or tunnel of your choice (for example `iptv.example.org` -> `localhost:8480`) and put
  that name in `config.toml` as `share_host = "iptv.example.org"` so the copied link uses it. TLS (https)
  is the proxy's job, and it should forward `X-Forwarded-For` so the SHARING badge can count
  viewers. `share_port` changes the port (the next port is used inside the PC to carry the
  stream, so both must be free). Without `share_host` the link is `http://localhost:8480/...`.
- **The link contains a secret** (a random 128-bit token kept in `settings.json`). Anyone who has the
  link can watch while sharing is on, so do not post it. Wrong or missing token = an empty 404.
  The token is part of the URL, so it also appears in the access logs of your reverse proxy.
- **Changing the link.** There is no "new link" button yet. Close the app, delete the
  `share_token` entry from `settings.json`, and start sharing again: a new token is made and
  the old link stops working.
- **Before an important game.** Make sure no scheduled recording overlaps it: a scheduled
  recording that starts ends sharing, and the phone then just shows "waiting". Keep the PC on AC
  power: while sharing is on the display is kept on too (otherwise Windows may suspend the PC).
- **Limits.** Live channels only (not movies or episodes); viewing only (no controls for the phone);
  no transcoding, so the phone must be able to play the channel's H.264/AAC (HEVC or 4K channels
  show no picture on most phones); needs `ffmpeg` (next to `iptv-player.exe` or on the PATH); the PC must
  stay on and the app must keep playing (sleep is blocked while sharing is on); Pause is off
  while sharing (a paused player would stall the phone); upstream bandwidth must cover about the
  stream's bitrate for each viewer; recording and sharing exclude each other (both use mpv's
  stream-record), and a scheduled recording that starts ends sharing. Sharing is off at every start.

## Build from source

1. **Toolchain**: Rust stable with MSVC (`rustup default stable-x86_64-pc-windows-msvc`).
   You also need Visual Studio Build Tools with the C++ workload.
2. **libmpv**: download the x86_64 dev package (`mpv-dev-x86_64-<date>-git-<hash>.7z`) from
   <https://github.com/shinchiro/mpv-winbuild-cmake/releases>, extract it with 7-Zip and put
   `libmpv-2.dll` in `./libmpv/`. Generate the MSVC import library `libmpv/mpv.lib` from the
   DLL (see `AGENTS.md`, section *libmpv*, for the `dumpbin` / `lib /def` steps). Both files
   are gitignored. You need mpv 0.38 or later.
3. **Build**: `cargo build --release`. The build script copies `libmpv-2.dll` next to
   `target/release/iptv-player.exe`.
4. **Run**: `target\release\iptv-player.exe`, or `cargo run --release -p iptv-player`.

### Release folder

`powershell -ExecutionPolicy Bypass -File scripts\package-release.ps1 [-Out <dir>]` builds
the release binary and writes a self-contained folder (default `dist\iptv-player\`, which
is gitignored) with `iptv-player.exe`, `libmpv-2.dll` and `config.example.toml`. The folder
runs on its own, and `dist\iptv-player.zip` (exe + DLL + LICENSE) is the file to hand out or upload
to a GitHub release: unzip it anywhere and start the exe. The first start creates `config.toml`
and asks for the playlist URL. The exe
and the DLL are the only files needed at runtime (`config.example.toml` is just a reference).

## Developer flags

- The release build is a windowed app and does not open a console window. If you start
  it from a terminal, its status and timing lines still go to that terminal. The prompt
  comes back right away and the lines appear after it. Debug builds keep a console.
- `--console` attaches the release build to the terminal it was started from. It also
  saves the frames that the "Next episode" credits check looked at, as PNG files under
  `scan-frames/<episode>-<time>/` in the data directory (named `NN_<seconds>s_<L>.png`,
  L = C credits, B black, K card such as an end logo, X content), and prints that folder. Useful for tuning the check
  on real shows; delete the folder when done. The Skip intro scans also save their frames,
  under `scan-frames/<episode> intro-<time>/` (`intro-ref` for the other episode compared with),
  named `<seconds>s_<L>.png`.
- `cargo run --release -p iptv-player --example intro_check -- --data-dir <dir> --name <text>
  --ref <text>` scans two cached episodes headlessly (4 parallel connections, like the app) and
  prints the intro span the Skip intro matcher finds and how long it took; `--example head_frames`
  saves the first minutes of one entry as PNG files over one connection. Close the app first;
  neither prints a URL.
- `--playlist-file <path.m3u>` parses a local M3U file instead of downloading
  `playlist_url` (no `config.toml` needed). F5 reads the file again.
- Startup timings and slow frames (> 25 ms) are printed to stderr.
- Favorites are keyed by the provider's numeric stream id. Channels without one (for
  example third-party `.../master.m3u8` links) are keyed by name and group instead, so
  renaming such a channel in the playlist drops its favorite.
- `cargo test --workspace` runs the unit tests. With `IPTV_SAMPLE=<path to a real
  .m3u>`, `cargo test --release --workspace -- --ignored --nocapture` runs the parse,
  library-build, cache and search performance tests.
- `cargo run --release -p iptv-player --example share_demo` is the headless check of the phone share
  (real libmpv and ffmpeg, ports 8483-8485 on 127.0.0.1; prints `RESULT: ALL CHECKS OK`).
- `cargo run -p iptv-player --example retry_demo` runs a headless end-to-end retry check
  against local ffmpeg/HTTP servers (needs `ffmpeg` on PATH and ports 8097-8099).
  `retry_demo --url-from-playlist <file.m3u> <group-title> <index> <secs>` plays one
  real entry headlessly. It prints only masked log lines and the status timeline.

## Known limitations

- Search folds case and diacritics. It does not unify Arabic spelling variants
  (alef forms, tashkeel), and results are not ranked by relevance.
- mpv opens http(s) through its own libcurl backend, so the `stream-lavf-o` reconnect
  options do nothing. The app's retry supervisor does the reconnecting.
- After a quick channel switch, the first retry of the new channel can come sooner than
  the backoff says. Log lines that arrive within 500 ms of the switch are ignored.
- Video is always decoded in software: hardware decoding showed corrupt video (black
  dashes) on the developer's graphics card. 4K streams get cheaper scaling and decoder
  settings so they keep up.
- Next episode: credits are recognised from small preview frames (bright text lines on a
  dark plain background). Credits over moving pictures are not recognised, so such
  episodes offer the next one only at the very end; unusual title cards on black near the
  end could be taken for credits. Not skipping content after the credits is best effort:
  frames are checked every 10 s, plain logo cards (dark or white) count as neither content
  nor credits, and a single frame that looks like content between credits is treated as noise, so a scene after the credits shorter than
  about 10 s (or in the last 3 s) can be missed, and frames come from the nearest keyframe, so the offer
  can appear a few seconds early. The offer always counts down 8 s and can be cancelled.
  The extra connection used for the check is closed when it is done (hovering the seek
  bar opens it again).
- Skip intro: only intros that look the same in two episodes are found (not cold opens later
  than ~4 minutes, nor intros that change every episode), and frames come from keyframes, so
  the jump can land a second or two off. The scan uses up to 4 provider connections of its own
  while it runs, next to the playing stream (and the preview connection if the seek bar is
  hovered); a provider with a low connection limit may refuse some (the others carry on) or all
  of them (no button).
- Programme guide: only on the Live tab in the normal view (not fullscreen, Favorites or the
  other tabs). The XMLTV file (about 2.6 MB, 117 of 5,449 channels had programmes on the
  developer's provider) is downloaded on every start and not cached; F5 does not refresh it, and
  a playlist URL entered after start-up is only used after a restart. Channels the provider has
  no guide for show "No programme information for this channel."
- Credentials: URLs are redacted in every log line and error message. The playlist
  cache contains the raw URLs, so keep the data directory private.

## Contributing

I'm open to contributions for great features I haven't thought of, and for fixes to bugs I haven't noticed.

If you want a very different workflow, then you're better off forking this repo and working with your agent harness to shape it to your willing.

## License

MIT, see `LICENSE`. The release zip also contains `libmpv-2.dll` (mpv), which has its own license terms (LGPL/GPL, depending on the build): see <https://mpv.io/>.

The phone share page bundles [hls.js](https://github.com/video-dev/hls.js) 1.5.17 (Apache-2.0, (c) Dailymotion); its notice is in `crates/iptv/assets/HLSJS-LICENSE.txt`.
