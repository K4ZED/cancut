<div align="center">

<a href="https://github.com/thumanggors/cancut/releases/latest"><img src="docs/gambar/hero-en.png" width="100%" alt="CanCut on Windows and Android, tucked behind a waistband that doubles as a video timeline"></a>

<a href="https://github.com/thumanggors/cancut/releases/latest"><img src="docs/gambar/download-windows.png" width="300" alt="Download for Windows"></a>&nbsp;&nbsp;<a href="https://github.com/thumanggors/cancut/releases/latest"><img src="docs/gambar/download-android.png" width="300" alt="Download for Android"></a>

<a href="https://github.com/thumanggors/cancut/releases/latest"><img src="https://img.shields.io/github/v/release/thumanggors/cancut?label=release&style=flat-square&labelColor=07111C&color=25B8C8" alt="release"></a> <a href="https://github.com/thumanggors/cancut/stargazers"><img src="https://img.shields.io/github/stars/thumanggors/cancut?label=stars&style=flat-square&labelColor=07111C&color=25B8C8" alt="stars"></a> <a href="LICENSE"><img src="https://img.shields.io/github/license/thumanggors/cancut?label=license&style=flat-square&labelColor=07111C&color=25B8C8" alt="license"></a> <a href="https://github.com/thumanggors/cancut/actions/workflows/rilis.yml"><img src="https://img.shields.io/github/actions/workflow/status/thumanggors/cancut/rilis.yml?branch=main&label=build&style=flat-square&labelColor=07111C" alt="build"></a>

[Bahasa Indonesia](README.md)

</div>

<img src="docs/gambar/pita.png" width="100%" alt="">

## Swap filters while the video plays

<img src="docs/gambar/demo-filter.gif" width="100%" alt="Switching filters in CanCut while the video plays">

The preview and the export are drawn by the same engine, so what you see is what you get.

> [!IMPORTANT]
> The interface is in Indonesian only for now. Help with translation is welcome; please open an issue first.

## Behind the waistband

<div align="center">

<img src="docs/gambar/feature-1.png" width="49%" alt="Effects panel: 120 effects, 118 filters and 106 transitions">&nbsp;<img src="docs/gambar/feature-2.png" width="49%" alt="Caption styles: subtitles are made from speech on your device, with 52 styles">
<img src="docs/gambar/feature-3.png" width="49%" alt="AI agent panel: write the idea and the AI assembles the video">&nbsp;<img src="docs/gambar/feature-4.png" width="49%" alt="Music panel: 72 tracks and 71 sound effects made from code">

</div>

**Also inside:** background removal without a green screen, face retouching, object tracking, speed curves, keyframes, `.cube` LUTs, text-based editing, SRT import and export, voice recording and text to speech. Export from 480p to 8K, MP4 or MOV, H.264 or HEVC.

## Why it exists

- **Your files stay on your device.** Auto subtitles, background removal and auto-reframing run locally.
- **No watermark, no sign-in.** Every editing feature works without an account.
- **Bring your own AI.** Claude, OpenAI, Gemini, OpenRouter or a local server, and you choose what it may see.
- **Open source.** One Rust codebase for both Windows and Android.

<img src="docs/gambar/pita.png" width="100%" alt="">

## Get started

1. Download from the [latest release](https://github.com/thumanggors/cancut/releases/latest): `.exe` for Windows, `.apk` for Android 10 and up (arm64).
2. Install it, open it, then press **Buat proyek** (on phones: **Video baru**).
3. Add a video, cut it on the timeline, then press **Ekspor**.

> [!NOTE]
> The Windows installer has no publisher certificate yet, so SmartScreen may warn you. Android will ask for permission to install from outside the Play Store. Auto subtitles download a speech model on first use.

**Won't open?** [File a report](https://github.com/thumanggors/cancut/issues) with your device model and Windows or Android version.

## Not there yet

- Official macOS, Linux and iOS builds. Proposals for [macOS](https://github.com/thumanggors/cancut/pull/6) and [Linux](https://github.com/thumanggors/cancut/pull/23) are open and not merged yet.
- Interface languages other than Indonesian.
- Google sign-in and cloud sync in the official release.
- Team editing, online templates, and AI image or video generation.

<details>
<summary><b>How it works</b></summary>

<br>

The UI uses [egui](https://github.com/emilk/egui). Effects, filters and transitions are rendered on the GPU through wgpu, with the same compositor for preview and export. FFmpeg runs as a separate process for decoding and encoding, and whisper.cpp handles speech recognition.

</details>

## Help stitch it

Bug reports, ideas and pull requests are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md). If CanCut is useful to you, a star helps other people find it.

## License

CanCut's code is licensed under [GPL-3.0](LICENSE), © 2026 Vexana Digital. Versions up to and including 0.5.2 were released under MIT. Bundled components keep their own licenses, including FFmpeg (GPL); see [LISENSI.md](LISENSI.md).

CanCut is an independent project and is not affiliated with CapCut or ByteDance.
