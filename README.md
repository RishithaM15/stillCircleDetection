# Still Circle Detection

Detects circles in a still image with OpenCV and draws them on top of the original. The sample image is the top of a can, and the program outlines each circle it finds and marks its center.

## How it works

1. **Load** the image (`can.png`).
2. **Preprocess.** Convert to grayscale and apply a 3×3 blur to cut down on noise, so small specks and texture don't get picked up as edges.
3. **Detect.** Run the Hough Circle Transform (`cv2.HoughCircles` with `HOUGH_GRADIENT`), which finds edges and then votes on which centers and radii best explain them.
4. **Draw.** For each detected circle, draw its outline in purple and a filled dot at its center in blue.
5. **Display** the result in a window. Press any key to step through the detections.

## Running it

```bash
pip install opencv-python numpy
python main.py
```

Keep `can.png` in the same folder as `main.py`, or change the path at the top of the script to use your own image.

## Tuning

These `HoughCircles` parameters control what counts as a circle:

| Parameter | Value | Effect |
|---|---|---|
| `minDist` | 20 | Minimum distance between detected centers |
| `param1` | 50 | Edge-detection threshold; higher means only strong edges count |
| `param2` | 30 | Vote threshold; lower finds more circles, including false positives |
| `minRadius` / `maxRadius` | 1 / 10000 | Range of circle sizes to look for |

## Tools

Python, OpenCV, NumPy

## Related projects

- [movingCanDetection](https://github.com/RishithaM15/movingCanDetection): the same idea applied frame by frame to video
- [rollingCanOverlay](https://github.com/RishithaM15/rollingCanOverlay): tracking a can as it rolls
