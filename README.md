# Parking Space Counter

A simple computer vision project that counts available parking spaces in a video stream using a precomputed mask and a lightweight classifier.

## Overview

- Reads a video and a binary mask of the parking lot layout.
- Extracts parking spot bounding boxes from connected components in the mask (`util.py:30`).
- Periodically reclassifies spots based on frame differences (`main.py:31`, `main.py:41`, `main.py:49`).
- Classifies each spot crop as empty or not using a pickled model (`util.py:11`, `util.py:14`).
- Draws green boxes for empty spots and red for occupied, and overlays the count (`main.py:67`, `main.py:70`, `main.py:72`).

## Requirements

- Python 3.8+
- Windows/macOS/Linux
- Pip

Install dependencies:

```bash
pip install -r requirements.txt
```

## Project Structure

- `main.py` — runs the parking space counter pipeline.
- `util.py` — utilities for spot extraction and classification.
- `requirements.txt` — Python dependencies.
- `mask_1920_1080.png` — example mask image used by the pipeline.
- `LICENSE.md` — MIT License.

## Setup

1. Place or update the mask file path in `main.py`:
   - Edit `mask` at `main.py:12` to point to your mask image.
2. Provide a video file:
   - Update `video_path` at `main.py:13` to your parking lot video.
   - The repository expects `./samples/parking_1920_1080_loop.mp4`; you can change it.
3. Provide the classifier model:
   - Put a `model.p` file in the project root, as loaded in `util.py:11`.
   - The model should output `0` for empty and `1` (or non‑zero) for not empty.

## Run

```bash
python main.py
```

- Press `q` to quit the window (`main.py:78`).

## How It Works

- Mask processing: connected components from the mask yield spot boxes (`main.py:20`, `util.py:30`).
- Spot selection cadence: reprocess spots every `step` frames (`main.py:31`).
- Diff heuristic: only reclassify spots with sufficient change (`main.py:49`).
- Classification: crops resized to `(15, 15, 3)` and passed to the model (`util.py:18`, `util.py:22`).
- Visualization: boxes and availability overlay drawn on each frame (`main.py:67`, `main.py:72`).

## Notes

- Ensure the mask aligns with the video resolution; connected components define parking spots.
- If you use a different resolution, regenerate a mask and update the paths.
- `model.p` is not included; you must provide or train a compatible classifier.

## License

This project is licensed under the MIT License. See `LICENSE.md` for details.