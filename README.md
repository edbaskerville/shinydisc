# shinydisc

An attempt at using <a href="https://tauri.app/">Tauri</a>, the Rust-backend/web-frontend cross-platform app platform alternative to Electron.

This app also happens to download my kids' photos/videos from <a href="https://mybrightwheel.com">Brightwheel</a>. Download logic adapted from <a href="https://github.com/pdumoulin/brightwheel-downloader">pdmoulin/brightwheel-downloader</a>. Entirely experimental and probably confused.

See Releases for Mac downloads.

Requires `pnpm` and `cargo` and [Tauri](https://v2.tauri.app/) installed.

To run in dev mode on Linux/Mac, try:


```sh
pnpm tauri dev
```

To build:

```sh
pnpm tauri build
```

(Tested last year once on Windows, didn't work, never got around to fixing it.)

