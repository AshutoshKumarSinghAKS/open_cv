# Crowd Monitoring System

A real-time crowd detection tool that uses a webcam feed and YOLOv8 to count people in a frame and trigger an alert when the count crosses a set threshold.

---

## How It Works

The script opens a video stream (webcam or file), runs YOLOv8 object detection on each frame, filters for the "person" class, draws bounding boxes around each detected person, and overlays a live count on the screen. If the number of people exceeds the defined threshold, a **Crowd Alert** warning is displayed in red.

---

## Requirements

- Python 3.8 or higher
- OpenCV
- Ultralytics (YOLOv8)

Install dependencies:

```bash
pip install opencv-python ultralytics
```

The model file `yolo11n.pt` will be downloaded automatically by Ultralytics the first time you run the script.

---

## Usage

```bash
python crowd_monitor.py
```

Press **Esc** to exit the window.

### Using a video file instead of a webcam

In the script, change this line:

```python
cap = cv2.VideoCapture(0)   
```

to:

```python
cap = cv2.VideoCapture("your_video.mp4")
```

### Changing the alert threshold

The default alert triggers when more than 10 people are detected. To change it, update this line near the top of the script:

```python
threshold = 10
```

---

## What You See on Screen

| Element | Description |
|---|---|
| Green bounding boxes | Each detected person |
| `People Count: N` | Live count in the top-left corner |
| `Crowd Alert!` in red | Appears when count exceeds the threshold |

---

## Notes

- The model uses the COCO dataset's class 0, which corresponds to "person".
- Detection accuracy depends on lighting, camera angle, and occlusion.
- For better accuracy on dense crowds, consider switching to a larger model like `yolov8s.pt` or `yolov8m.pt` at the cost of some speed.
- The script processes frames in real time; performance depends on your hardware. A GPU will significantly improve frame rate.

---

## File Structure

```
crowd_monitor.py    # Main script
yolo11n.pt          # YOLOv8 nano model (auto-downloaded on first run)
```
