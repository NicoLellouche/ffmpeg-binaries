# ffmpeg-binaries

Pinned FFmpeg binaries consumed by [Lucy](https://github.com/NicoLellouche/lucie-app)'s `build.rs` at compile time.

Releases are versioned by URL path in `lucie-app/frontend/src-tauri/build/ffmpeg.rs`. Do not delete release assets — they are referenced from CI.

## Current release: `0.0.1`

| Asset | Target |
|---|---|
| `ffmpeg80arm.zip` | macOS ARM64 (aarch64-apple-darwin) |
| `ffmpeg-8.0.1-essentials_build.zip` | Windows x64 (from gyan.dev) |
