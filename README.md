# Camera Image Capture (`captureimages`)

A Windows CLI utility that wraps [FFmpeg](https://ffmpeg.org/) (via DirectShow) to automate timed image sequence capture from a connected camera and organize frames by date, analyte concentration (`Cu` and `Fe`), and replicate number.

## Overview

`app.py` provides an interactive command-line workflow (prompts in Spanish) designed to simplify repeated laboratory image captures without manually typing `ffmpeg` commands. A pre-built Windows executable (`output/app.exe`) is also included for running the tool without a Python installation.

Each capture session records for **120 seconds** (`-t 120`) using a `2048M` real-time buffer (`-rtbufsize 2048M`) at the user-specified frame rate (`fps`) and saves frames using a structured filename format:

```text
imagenes/<DD-MM-YYYY>/<Cu>gL_<Fe>gL_12V_N00<replicate>F%04d.<format>
```

For example: `imagenes/04-07-2022/00.0gL_00.0gL_12V_N001F0001.jpg`.

## Repository Structure

```text
captureimages/
├── app.py                     # Interactive Python wrapper around FFmpeg
├── output/
│   ├── app.exe                # Standalone Windows executable built from app.py
│   └── imagenes/              # Sample captured image sets organized by date
│       ├── 03-07-2022/        # 20 sample .jpg frames
│       └── 04-07-2022/        # 120 sample .jpg frames
├── .gitignore
└── README.md
```

## Requirements

- **Operating System:** Windows (uses FFmpeg's DirectShow input `-f dshow` and the `cls` shell command).
- **[FFmpeg](https://ffmpeg.org/):** Must be installed and available on the system `PATH`.
- **Python 3** (standard library only: `os`, `shutil`) — required only if running or modifying `app.py` directly.
- **[Auto PY to EXE](https://github.com/brentvollebregt/auto-py-to-exe)** *(optional)* — for rebuilding `app.exe` after modifying `app.py`.

## Usage

### Option 1: Run the Pre-Built Executable

1. Ensure `ffmpeg` is available on your `PATH`.
2. Run `output/app.exe` from inside the `output/` directory (so the existing `output/imagenes/` folder is found).

### Option 2: Run from Python

```bash
git clone https://github.com/maniconaji/captureimages.git
cd captureimages
mkdir imagenes
python app.py
```

> **Note:** `app.py` creates the date subfolder via `os.mkdir("imagenes/" + fecha)`, so the parent `imagenes/` directory must already exist in the current working directory before running.

### Interactive Workflow

1. **Initial session parameters** (asked once on startup):
   - **Date** (`DD-MM-YYYY`) — creates `imagenes/<date>/`.
   - **FPS** (frames per second, integer).
   - **Camera name** — the DirectShow video device name.
   - **Image format** — e.g., `jpg` or `png`.
2. **Per-capture parameters** (asked on every run):
   - **Change camera properties?** — opens the DirectShow device properties dialog (`-show_video_device_dialog true`) when answered affirmatively. This should be done at least once after every computer reboot.
   - **Cu concentration** (g/L).
   - **Fe concentration** (g/L).
   - **Sample replicate number**.
3. **Repeat or exit:** After each 120-second capture finishes, the terminal clears and asks whether to run another capture.

> **Input note:** Affirmative prompts expect `si` **without an accent** (`SI`, `Si`, or `si` are accepted). Any other input exits the loop or skips the camera properties dialog.

## Rebuilding the Executable

To customize capture parameters (such as duration, voltage label, or buffer size):

1. Edit `app.py`.
2. Package it into a new executable using [Auto PY to EXE](https://github.com/brentvollebregt/auto-py-to-exe).
