<div align="center">

<a href="https://github.com/thumanggors/cancut/releases/latest"><img src="docs/gambar/hero.png" width="100%" alt="CanCut di Windows dan Android, terselip di balik karet celana yang sekaligus menjadi timeline video"></a>

<a href="https://github.com/thumanggors/cancut/releases/latest"><img src="docs/gambar/unduh-windows.png" width="300" alt="Unduh untuk Windows"></a>&nbsp;&nbsp;<a href="https://github.com/thumanggors/cancut/releases/latest"><img src="docs/gambar/unduh-android.png" width="300" alt="Unduh untuk Android"></a>

<a href="https://github.com/thumanggors/cancut/releases/latest"><img src="https://img.shields.io/github/v/release/thumanggors/cancut?label=rilis&style=flat-square&labelColor=07111C&color=25B8C8" alt="rilis"></a> <a href="https://github.com/thumanggors/cancut/stargazers"><img src="https://img.shields.io/github/stars/thumanggors/cancut?label=bintang&style=flat-square&labelColor=07111C&color=25B8C8" alt="bintang"></a> <a href="LICENSE"><img src="https://img.shields.io/github/license/thumanggors/cancut?label=lisensi&style=flat-square&labelColor=07111C&color=25B8C8" alt="lisensi"></a> <a href="https://github.com/thumanggors/cancut/actions/workflows/rilis.yml"><img src="https://img.shields.io/github/actions/workflow/status/thumanggors/cancut/rilis.yml?branch=main&label=build&style=flat-square&labelColor=07111C" alt="build"></a>

[English](README.en.md)

</div>

<img src="docs/gambar/pita.png" width="100%" alt="">

## Ganti filter sambil videonya jalan

<img src="docs/gambar/demo-filter.gif" width="100%" alt="Mengganti filter di CanCut saat video sedang diputar">

Pratinjau dan hasil ekspor digambar oleh mesin yang sama, jadi yang Anda lihat adalah yang Anda dapat.

## Di balik karetnya

<div align="center">

<img src="docs/gambar/fitur-1.png" width="49%" alt="Panel efek CanCut: 120 efek, 118 filter, dan 106 transisi">&nbsp;<img src="docs/gambar/fitur-2.png" width="49%" alt="Panel gaya subtitle: subtitle dibuat dari ucapan di perangkat Anda, dengan 52 gaya">
<img src="docs/gambar/fitur-3.png" width="49%" alt="Panel Agent AI: tulis ide video, lalu AI menyusunnya">&nbsp;<img src="docs/gambar/fitur-4.png" width="49%" alt="Panel musik: 72 musik dan 71 efek suara buatan sendiri">

</div>

**Juga ada:** hapus latar tanpa layar hijau, retouch wajah, lacak objek, kurva kecepatan, keyframe, LUT `.cube`, edit video lewat teks, impor dan simpan SRT, rekam suara, serta teks jadi suara. Ekspor dari 480p sampai 8K, dalam MP4 atau MOV, dengan H.264 atau HEVC.

## Kenapa CanCut

- **File Anda tetap di perangkat.** Subtitle otomatis, hapus latar, dan bingkai otomatis diproses di komputer atau HP Anda sendiri.
- **Tidak ada watermark, tidak wajib masuk.** Semua fitur edit bisa dipakai tanpa akun.
- **AI pilihan Anda sendiri.** Claude, OpenAI, Gemini, OpenRouter, atau server lokal. Anda menentukan data apa yang boleh dikirim.
- **Kodenya terbuka.** Ditulis dengan Rust, satu basis kode untuk Windows dan Android.

<img src="docs/gambar/pita.png" width="100%" alt="">

## Mulai

1. Unduh dari [halaman rilis](https://github.com/thumanggors/cancut/releases/latest): `.exe` untuk Windows, `.apk` untuk HP Android 10 ke atas (arm64).
2. Pasang, buka, lalu tekan **Buat proyek** (di HP: **Video baru**).
3. Masukkan video, potong di timeline, lalu tekan **Ekspor**.

> [!NOTE]
> Installer Windows belum memakai sertifikat penerbit, jadi SmartScreen bisa menampilkan peringatan. Android akan meminta izin memasang aplikasi dari luar Play Store. Subtitle otomatis mengunduh model suara saat pertama kali dipakai.

**Tidak bisa dibuka?** [Buat laporan](https://github.com/thumanggors/cancut/issues) dengan tipe perangkat dan versi Windows atau Android Anda.

## Yang belum ada

- Versi resmi macOS, Linux, dan iOS. Usulan untuk [macOS](https://github.com/thumanggors/cancut/pull/6) dan [Linux](https://github.com/thumanggors/cancut/pull/23) sudah masuk dan belum digabung.
- Tampilan dalam bahasa selain Indonesia.
- Login Google dan sinkronisasi cloud belum aktif di rilis resmi.
- Kerja tim dalam satu proyek, pustaka templat online, dan pembuatan gambar atau video dengan AI.

<details>
<summary><b>Cara kerjanya</b></summary>

<br>

Antarmukanya memakai [egui](https://github.com/emilk/egui). Efek, filter, dan transisi digambar GPU lewat wgpu, dengan compositor yang sama untuk pratinjau dan ekspor. FFmpeg membaca dan menulis video sebagai program terpisah, dan whisper.cpp mengubah ucapan menjadi teks.

Rincian kode, tes, dan cara membuat rilis ada di [catatan pengembangan](docs/PENGEMBANGAN.md).

</details>

## Ikut menjahit

Laporan bug, ide, dan pull request diterima. Mulai dari [CONTRIBUTING.md](CONTRIBUTING.md). Kalau CanCut berguna, beri bintang supaya orang lain ikut menemukannya.

## Lisensi

Kode CanCut berlisensi [GPL-3.0](LICENSE), © 2026 Vexana Digital. Anda boleh memakai, mengubah, dan membagikannya; versi ubahan yang dibagikan harus tetap open source dengan lisensi yang sama. Versi 0.5.2 dan sebelumnya dirilis dengan lisensi MIT. Komponen lain memakai lisensinya masing-masing, termasuk FFmpeg (GPL); daftarnya ada di [LISENSI.md](LISENSI.md).

CanCut adalah proyek independen dan tidak terkait dengan CapCut atau ByteDance.
