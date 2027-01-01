# Object Disappearance Monitoring | YOLO & Rule-Based Vision

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)

A prototype for flagging potentially noteworthy object disappearances in a camera stream. It combines pretrained YOLOv8n detections and persistent tracking with lightweight spatial and temporal rules, without training a separate theft classifier.

## Pipeline

```mermaid
flowchart LR
 A[Camera feed] --> B[YOLOv8n + tracking]
 B --> C[IoU / area filtering]
 C --> D[Object presence state]
 D --> E[Grace period and occlusion checks]
 E --> F[Review alert / return recovery]
```

- Monitors selected COCO objects (bottle, phone and mouse).
- Uses IoU and center-distance matching to recover reappearing objects.
- Applies configurable frame-based thresholds and a temporary on-screen alert.

## Run locally

```bash
pip install ultralytics opencv-python
python theft_detector.py
```

Before running, replace the placeholder network address in [theft_detector.py](theft_detector.py) with an authorized video stream, local video, or webcam index. Press Q to quit.

## Limitations

Disappearance may result from occlusion, normal movement, camera changes or missed detections; the system cannot determine intent or prove theft. Treat alerts as prompts for human review, not accusations. No labeled evaluation dataset, trained theft classifier or validated false-positive performance is included.
