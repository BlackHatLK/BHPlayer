# Changelog

## v1.1.0 — AMOLED Pro Studio Edition
- **Real-Time Gemini AI Translation:** Lookahead 20-cue batching, strict target-script enforcement with self-correction retry, automatic HTTP 429 rate-limit backoff, and 30-second **Get Free Key → Paste & Verify** wizard.
- **4-Stage Auto-Subtitle Waterfall:** Local `.srt`/`.vtt`/`.ass` → fast streaming embedded MKV/MP4 extraction (`~1s` first cues on 10 GB+ files + local cache) → keyless online English subtitle download → automatic **Whisper AI** 30-second chunked speech-to-text streaming directly into Gemini translation.
- **Professional 2-Pane Sub Studio (`F2`):** Sidebar navigation (*Gemini AI*, *Live Timeline*, *Sources & Whisper*, *Style & Position*) with live cinema preview and **free X / Y subtitle positioning**.
- **AMOLED Pro Player UI:** Frameless video stage, double-click fullscreen, right-click & `☰` context menu, compact pro toolbar with combined `[✦ AI Sub | ⚙]` split pill, A-B loop, frame step, aspect ratio cycle, and smart bottom-edge blurred video glass.
- **Pro Engine Settings (`Ctrl+,`) & Network Streaming (`Ctrl+U`):** Hardware decoder selection (`Auto`, `D3D11VA`, `DXVA2`, `CPU`), video output, deinterlace, caching, HTTP/HLS/DASH/RTSP/RTMP streaming with custom Referer/User-Agent, and dedicated activity logging (`%LocalAppData%\BHPlayer\bhplayer.log`).
- **Custom BH Player Branding:** New obsidian glass + copper-orange app logo and multi-resolution Windows icon.
