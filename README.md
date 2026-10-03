# SubCraft

![Python](https://img.shields.io/badge/Python-3.9+-3776AB?logo=python&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-UI-FF7C00?logo=gradio&logoColor=white)
![faster-whisper](https://img.shields.io/badge/faster--whisper-STT-412991)
![FFmpeg](https://img.shields.io/badge/FFmpeg-Video-007808?logo=ffmpeg&logoColor=white)
![Hugging Face Spaces](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Spaces-FFD21E)

SubCraft is a web app that automatically generates and burns English subtitles into your videos. Upload a clip, and SubCraft transcribes the speech with [faster-whisper](https://github.com/SYSTRAN/faster-whisper), renders the captions, and uses [FFmpeg](https://ffmpeg.org/) to burn them directly into the video.

You can produce either plain subtitles or fully stylized captions, with control over font, size, colors, borders, outline, shadow, and on-screen placement. A live preview lets you see how your stylized captions will look before committing to the full render.

## Table of Contents

- [Live Application](#live-application)
- [Features](#features)
- [Project Structure](#project-structure)
  - [How it works](#how-it-works)
- [Prerequisites](#prerequisites)
  - [Installing FFmpeg](#installing-ffmpeg)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Tech Stack](#tech-stack)
- [Troubleshooting](#troubleshooting)

## Live Application

SubCraft is deployed and running on Hugging Face Spaces. Try it now without installing anything:

**[huggingface.co/spaces/m1umair/sub-craft](https://huggingface.co/spaces/m1umair/sub-craft)**

## Features

- **Automatic transcription** of speech to text using the Whisper `tiny` model (CPU-friendly, quantized to `int8`).
- **Two subtitle modes:**
  - *Plain* — standard `.srt` subtitles burned into the video.
  - *Stylized* — customizable `.ass` subtitles with full styling control.
- **Styling options** — font family, font size, primary/back color, border style, outline, shadow, and alignment (9-position grid).
- **Live preview** of stylized captions before rendering the full video.
- **Downloads** for both the captioned video and the subtitle file (`.srt` or `.ass`).
- **Sample video** included so you can try the app without uploading anything.
- Simple [Gradio](https://www.gradio.app/) web interface — runs locally in your browser.

> Note: Uploaded videos are limited to **25 MB** to keep processing fast and lightweight.

## Project Structure

```
sub-craft/
├── app.py              # Entry point — launches the Gradio app
├── ui.py               # Gradio UI layout and event wiring
├── backend.py          # Core logic: audio extraction, transcription, subtitle burning
├── requirements.txt    # Python dependencies
├── packages.txt        # System-level packages (ffmpeg)
├── media/
│   ├── samples/        # Bundled sample video
│   ├── previews/       # Preview input/output used by the styling preview
│   ├── audios/         # Temporary extracted audio (created at runtime)
│   ├── outputs/        # Rendered captioned videos (created at runtime)
│   └── subtitles/      # Generated .srt / .ass subtitle files (created at runtime)
└── README.md
```

### How it works

1. **`app.py`** imports the Gradio `demo` from `ui.py` and launches it.
2. **`ui.py`** builds the interface and connects buttons to backend functions.
3. **`backend.py`** does the heavy lifting:
   - `extract_audio` pulls the audio track from the video with MoviePy.
   - The Whisper model transcribes the audio into timed segments.
   - `write_srt_file` / `write_ass_file` convert segments into subtitle files.
   - `burn_srt_subtitle` / `burn_ass_subtitle` use FFmpeg to burn captions into the output video.

## Prerequisites

- **Python 3.9 or newer**
- **FFmpeg** installed and available on your system `PATH` (see `packages.txt`)

### Installing FFmpeg

- **Windows:** Download a build from [ffmpeg.org](https://ffmpeg.org/download.html) (or install via `winget install Gyan.FFmpeg` / `choco install ffmpeg`), then make sure the `bin` folder is on your `PATH`.
- **macOS:** `brew install ffmpeg`
- **Linux (Debian/Ubuntu):** `sudo apt update && sudo apt install ffmpeg`

Verify the install:

```bash
ffmpeg -version
```

## Getting Started

### 1. Clone the repository

```bash
git clone <repository-url>
cd sub-craft
```

### 2. Create and activate a virtual environment

**Windows (cmd):**

```cmd
python -m venv env
env\Scripts\activate
```

**macOS / Linux:**

```bash
python3 -m venv env
source env/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

This installs `gradio`, `moviepy`, and `faster-whisper`.

> On first run, `faster-whisper` downloads the Whisper `tiny` model weights automatically. This requires an internet connection and may take a moment.

### 4. Run the app

```bash
python app.py
```

Gradio will print a local URL (typically `http://127.0.0.1:7860`). Open it in your browser.

## Usage

1. **Upload a video** (25 MB or less) using the upload box, or click **Use Sample Video** to try the bundled clip.
2. **Choose a subtitle type:**
   - **Plain** — generates standard `.srt` captions.
   - **Stylized** — reveals the styling panel and live preview.
3. For stylized captions, adjust the **font, size, colors, border, outline, shadow, and alignment**, then click **Preview Subtitle** to see a sample render.
4. Click **Generate Subtitle** to transcribe and burn captions into your video.
5. Use **Download Video** and **Download Subtitle** to save the results.
6. Click **Clear** to reset and start over.

## Tech Stack

- **[Gradio](https://www.gradio.app/)** — web UI
- **[faster-whisper](https://github.com/SYSTRAN/faster-whisper)** — speech-to-text transcription
- **[MoviePy](https://zulko.github.io/moviepy/)** — audio extraction
- **[FFmpeg](https://ffmpeg.org/)** — subtitle rendering and video encoding

## Troubleshooting

- **`ffmpeg: command not found` (or subtitle burning fails):** FFmpeg isn't installed or isn't on your `PATH`. Reinstall it and confirm with `ffmpeg -version`.
- **"Video exceeds 25 MBs limit":** Compress or trim your video below 25 MB before uploading.
- **Slow first run:** The Whisper model is downloaded once on first use and cached for later runs.
