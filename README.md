<div align="center">

<img src="bhplayer.png" alt="BH Player Logo" width="112" />

# BH Player

**A modern AMOLED Windows desktop video player with real-time Gemini AI subtitle translation, local Whisper Speech-to-Text, keyless online subtitle fetching, and hardware-accelerated LibVLC playback.**

[![Release](https://img.shields.io/github/v/release/BlackHatLK/BHPlayer?style=for-the-badge&color=F27446)](https://github.com/BlackHatLK/BHPlayer/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/BlackHatLK/BHPlayer/total?style=for-the-badge&color=22C55E)](https://github.com/BlackHatLK/BHPlayer/releases)
[![Stars](https://img.shields.io/github/stars/BlackHatLK/BHPlayer?style=for-the-badge&color=F59E0B)](https://github.com/BlackHatLK/BHPlayer/stargazers)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-0078D6?style=for-the-badge&logo=windows)](https://github.com/BlackHatLK/BHPlayer/releases/latest)
[![Gemini AI](https://img.shields.io/badge/Gemini%20AI-Live%20Translation-8E75B2?style=for-the-badge)](https://aistudio.google.com/apikey)
[![Whisper AI](https://img.shields.io/badge/Whisper%20AI-Local%20Speech--to--Sub-10A37F?style=for-the-badge)](https://github.com/BlackHatLK/BHPlayer)

</div>

---

## Key Features

### Real-Time Gemini AI Subtitle Translation
- **Instant Lookahead Translation:** Translates upcoming dialogue in smart batches so subtitles appear smoothly ahead of playback — even when you seek anywhere in a 2-hour movie.
- **Strict Script Purity:** Enforces native script accuracy for Sinhala, Tamil, Hindi, Japanese, Korean, Arabic, and 18+ languages with automatic self-correction against mixed-script leaks.
- **Dual Subtitles & Tone Control:** Display translated + original text together, choose dialogue tone (*Natural Movie Dialogue*, *Literal*, *Casual*, *Formal*), and export translated `.SRT` files in one click.
- **30-Second Free Setup:** Built-in **Get Free Key → Paste & Verify** helper connects to Google AI Studio's free tier with smart rate-limit handling.

### 4-Stage Automatic Subtitle Pipeline
Start playing any movie or episode and **BH Player** automatically handles subtitles end-to-end:

| Stage | Source | How It Works |
| :---: | :--- | :--- |
| **1** | **Local Subtitle File** | Auto-loads matching `.srt`, `.vtt`, `.ass`, or `.ssa` next to the video. |
| **2** | **Embedded MKV / MP4 Track** | Fast streaming extraction via `ffmpeg` — first cues load & translate in **~1 second** even on 10 GB+ files, with local caching for instant reopen. |
| **3** | **Online Subtitle Downloader** | Keyless automatic movie/series detection + file-hash sync matching to fetch English `.srt` subtitles automatically. |
| **4** | **Whisper AI Speech-to-Text** | If no local, built-in, or online subtitle exists, generates live captions directly from the video's audio in fast 30-second chunks (100% local via `Whisper.net`) and translates them live into your chosen language. |

### Pro Hardware-Accelerated Video Engine (LibVLC)
- **Full Format & Codec Support:** MKV, MP4, AVI, MOV, WebM, HEVC/H.265 10-bit, HDR, multi-track audio, and embedded subtitles.
- **Network Streaming (`Ctrl+U`):** Play direct HTTP/HTTPS videos, HLS (`.m3u8`), DASH (`.mpd`), RTSP, RTMP, and UDP streams with custom cache, optional HTTP Referer & User-Agent, and Recent Streams history.
- **Pro Decoder Controls (`Ctrl+,`):** Choose Hardware Decoder (**Auto**, **D3D11VA**, **DXVA2**, **Software CPU**), Video Output renderer, CPU decoder threads, H.264/HEVC skip loop filter, deinterlacing mode & filter, local/network caching, and pitch-preserving audio time-stretch.

### AMOLED Pro UI & Standalone Sub Studio
- **Distraction-Free Viewport:** Pure `#000000` AMOLED black video stage with zero top menu bar clutter, **double-click fullscreen**, **right-click & `☰` context menu**, mouse-wheel volume, and smart bottom-edge blurred video glass (only when non-black video reaches the toolbar).
- **Compact Pro Toolbar:** Quick access to Open File, Network Stream, Volume, Transport (`-10s` / `+10s` / Frame Step / A-B Loop), Screenshot, Aspect Ratio cycle, Speed, combined **`[✦ AI Sub | ⚙]`** split pill, Playlist, Pro Settings, and Fullscreen.
- **2-Pane Sub Studio (`F2`):** Standalone resizable dark window with **Gemini AI**, **Live Timeline** (click any line to jump + sync `±100ms`), **Sources & Whisper** (one-click Tiny/Base/Small model downloader), and **Style & Position** (font, colors, background opacity, and **free X / Y subtitle positioning** with live preview).
- **Clean Activity Logging:** Dedicated auto-rotating log file at `%LocalAppData%\BHPlayer\bhplayer.log` with an in-app Log Viewer under **Player Settings → Activity Log**.

---

## Keyboard & Mouse Shortcuts

| Input | Action | Input | Action |
| :--- | :--- | :--- | :--- |
| **`Double-Click`** | Toggle Fullscreen on Video | **`Ctrl + O`** | Open Video File |
| **`Right-Click`** | Open Full Context Menu | **`Ctrl + U`** | Open Network Stream / URL |
| **`Mouse Wheel`** | Volume ±5% | **`Ctrl + Shift + V`** | Play Stream URL from Clipboard |
| **`Space`** | Play / Pause | **`Ctrl + Shift + O`** | Load External Subtitle |
| **`Left` / `Right`** | Jump ±5s (`Shift` ±30s) | **`Ctrl + ,`** | Player Settings & Logs |
| **`E`** | Step Forward 1 Frame | **`F2` / `F3`** | Sub Studio / Sources & Whisper |
| **`[` / `]` / `\`** | Set A / Set B / Clear Loop | **`L`** | Toggle Playlist Window |
| **`F` / `Alt+Enter`** | Toggle Fullscreen | **`T` / `V` / `D`** | Toggle AI Sub / Subs / Dual |
| **`M` / `Up` / `Down`** | Mute / Volume ±5% | **`Ctrl + S` / `Ctrl + T`** | Screenshot / Always on Top |

---

## Download & Quick Start

Head to the **[Latest Release (v1.1.0)](https://github.com/BlackHatLK/BHPlayer/releases/latest)**:

| Build | Platform | Size | Best For |
| :--- | :--- | :---: | :--- |
| **[`BHPlayer-v1.1.0-win-x64-Portable.zip`](https://github.com/BlackHatLK/BHPlayer/releases/download/v1.1.0/BHPlayer-v1.1.0-win-x64-Portable.zip)** | Windows 10 / 11 (x64) | 106 MB | **Self-Contained Portable** — includes .NET 10 Desktop Runtime, LibVLC, and Whisper.net. Unzip and double-click `BHPlayer.exe`, **no install required**. |

### Getting Started
1. Download and extract **`BHPlayer-v1.1.0-win-x64-Portable.zip`** *(Windows 10 / 11 64-bit)*.
2. *(Optional, recommended)* Install FFmpeg for embedded subtitle extraction & Whisper audio decoding:
   ```powershell
   winget install Gyan.FFmpeg
   ```
3. Launch **`BHPlayer.exe`**, click the **`⚙`** icon next to **✦ AI Sub** to open **Sub Studio**, and click **Get Free Key → Paste & Verify** to connect your free Gemini API key.
4. *(Optional)* Open **Sub Studio → Sources & Whisper** to download a local Whisper model (`Tiny` 75 MB, `Base` 142 MB, or `Small` 466 MB) for automatic speech-to-text on videos without subtitles.
5. Drag and drop any movie or press **`Ctrl+O`** / **`Ctrl+U`** to play!

---

## License & Source Policy

**BH Player** is freeware distributed as compiled Windows builds. Source code is proprietary and kept private. See [LICENSE](LICENSE) for details.

---

<div align="center">

Made with ❤️ by **[BlackHatLK](https://github.com/BlackHatLK)** · Powered by **LibVLC**, **Gemini AI**, and **Whisper.net**

If you find **BH Player** useful, please give the repo a **⭐ Star**!

</div>
