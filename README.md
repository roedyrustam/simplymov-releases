<div align="center">

<img src="assets/icon.png" width="96" alt="Logo SimplyMov">

# SimplyMov

**Ubah ide cerita jadi video YouTube, Shorts, dan Microdrama, dari naskah sampai MP4, dalam satu aplikasi desktop.**

[![Rilis terbaru](https://img.shields.io/github/v/release/roedyrustam/simplymov-releases?style=flat-square&label=versi&color=5e81ff)](https://github.com/roedyrustam/simplymov-releases/releases/latest)
[![Total unduhan](https://img.shields.io/github/downloads/roedyrustam/simplymov-releases/total?style=flat-square&label=unduhan&color=2e7d32)](https://github.com/roedyrustam/simplymov-releases/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS-151821?style=flat-square)](#kebutuhan-sistem)

### [⬇️ Unduh versi terbaru](https://github.com/roedyrustam/simplymov-releases/releases/latest)

<img src="assets/storyboard.jpg" width="100%" alt="Storyboard SimplyMov: karakter konsisten, rencana visual per adegan, dan suara multi-pembicara">

</div>

## Unduh

Buka halaman **[Rilis Terbaru](https://github.com/roedyrustam/simplymov-releases/releases/latest)**, lalu pilih file sesuai komputermu di bagian **Assets**:

| Komputer | File |
|---|---|
| Windows 10 / 11 (64-bit) | `SimplyMov-Setup-<versi>.exe` |
| Mac Apple Silicon (M1, M2, M3, M4) | `SimplyMov-<versi>-arm64.dmg` |
| Mac Intel | `SimplyMov-<versi>-x64.dmg` |

> File `latest.yml` dan `.blockmap` dipakai fitur pembaruan otomatis. Kamu tidak perlu mengunduhnya.

## Cara pasang

### Windows
1. Jalankan `SimplyMov-Setup-<versi>.exe`.
2. Jika muncul layar biru **"Windows protected your PC"**, klik **More info** → **Run anyway**. Peringatan ini muncul karena installer belum ditandatangani dengan sertifikat code-signing berbayar, bukan karena berbahaya.
3. Pilih folder instalasi, lalu selesai. Pintasan **SimplyMov** dibuat di Desktop.

### macOS
1. Buka file `.dmg`, lalu seret **SimplyMov** ke folder **Applications**.
2. Saat pertama kali dibuka, jika muncul pesan *"SimplyMov can't be opened because Apple cannot check it"*: buka **System Settings → Privacy & Security**, gulir ke bawah, lalu klik **Open Anyway**.
   Alternatif lewat Terminal:
   ```bash
   xattr -cr /Applications/SimplyMov.app
   ```

### Pembaruan
Setelah terpasang, SimplyMov memeriksa versi baru secara otomatis dan menawarkan pembaruan dari dalam aplikasi. Kamu tidak perlu mengunduh ulang secara manual.

## Apa yang bisa dilakukan

- **Naskah 3-jalur otomatis:** Visual Adegan, Voice-Over Narasi, dan Dialog Karakter, ditulis oleh Google Gemini atau provider lain lewat SinapsAI (OpenRouter gratis, Groq, Ollama lokal).
- **Visual konsisten karakter:** lembar karakter 3-panel, gambar adegan (Nano Banana / Imagen), video AI (Veo), atau provider sendiri (fal.ai, Replicate, ComfyUI lokal).
- **Suara multi-pembicara:** Gemini TTS (30+ suara), Edge-TTS gratis tanpa kunci, voice cloning, atau rekaman mikrofonmu sendiri.
- **Caption otomatis kata per kata:** Whisper lokal atau Groq Whisper, dengan gaya caption 16:9 dan 9:16.
- **Editor timeline multi-track:** potong, susun, musik, overlay, dan pratinjau yang identik dengan hasil ekspor.
- **Ekspor MP4 berakselerasi GPU:** plus Creator Pack (judul, deskripsi, tag, thumbnail) dan ekspor ke Premiere / DaVinci (`.FCPXML` / `.EDL`).
- **1-Click Autopilot:** dari satu ide langsung jadi video siap unggah.
- **Integrasi agen AI (MCP):** bisa dikendalikan dari Antigravity, Claude, Cursor, VS Code, dan lainnya.

<div align="center">
<img src="assets/beranda.png" width="100%" alt="Beranda SimplyMov">
</div>

## Kebutuhan sistem

| | Minimum |
|---|---|
| Sistem operasi | Windows 10/11 64-bit, atau macOS 12+ (Apple Silicon / Intel) |
| RAM | 8 GB (16 GB disarankan untuk video AI dan ekspor 1080p) |
| Penyimpanan | ±1 GB untuk aplikasi + ruang untuk proyek video |
| Internet | Dibutuhkan untuk layanan AI; edit dan ekspor berjalan offline |

**Kunci API (bawa sendiri):** cukup satu kunci Google Gemini gratis dari [Google AI Studio](https://aistudio.google.com/apikey) untuk naskah, gambar, video, dan suara. Tanpa kunci pun kamu tetap bisa memakai Edge-TTS dan OpenRouter gratis.

## Privasi

- Kunci API disimpan **terenkripsi di komputermu** (Windows DPAPI / macOS Keychain) dan hanya dikirim ke layanan masing-masing.
- Proyek, naskah, dan media tersimpan **lokal** di komputermu, tanpa server SimplyMov di tengahnya.

## Bantuan & laporan masalah

Menemukan bug atau punya saran? Buka **[Issues](https://github.com/roedyrustam/simplymov-releases/issues)** dan sertakan:
- versi SimplyMov dan sistem operasi;
- langkah untuk mengulang masalahnya;
- laporan diagnostik dari **Pengaturan → Tentang → Salin laporan diagnostik**. Laporan ini tidak berisi kunci API.

---

<div align="center">
<sub>Repo ini hanya berisi file installer resmi. © Roedy Rustam</sub>
</div>
