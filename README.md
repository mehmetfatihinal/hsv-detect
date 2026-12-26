# hsv-detect

Python script using OpenCV to detect black lines/lanes in videos via HSV color space, CLAHE contrast enhancement, and dual thresholding.

## Files

- `1.py` — Line detection script with interactive trackbars and keyboard shortcuts

## Usage

```bash
pip install opencv-python numpy
python3 1.py --video path/to/video.mp4 --show-mask --resize 640
```

## Shortcuts

- `q` / `ESC`: Quit
- `p`: Pause / Resume
- `s`: Save screenshot
- `1` / `2` / `3`: Seek within video
- `r`: Reset
