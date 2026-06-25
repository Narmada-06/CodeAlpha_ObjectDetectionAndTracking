# CodeAlpha - Object Detection and Tracking

## Project Overview

This project performs real-time object detection and tracking using YOLOv8 and OpenCV. The system detects objects from a webcam feed, draws bounding boxes around them, and tracks them across frames using ByteTrack.

## Features

* Real-time webcam video input
* Object detection using YOLOv8
* Bounding boxes and object labels
* Object tracking using ByteTrack
* Unique tracking IDs for detected objects
* Real-time display of detection results

## Technologies Used

* Python
* OpenCV
* YOLOv8 (Ultralytics)
* ByteTrack
* Torch

## Installation

```bash
pip install -r requirements.txt
```

## Run the Project

```bash
python object_detection.py
```

## Output

The application:

1. Opens the webcam.
2. Detects objects in real time.
3. Draws bounding boxes around detected objects.
4. Assigns tracking IDs to objects.
5. Displays the processed video feed.

## Requirements

* ultralytics
* opencv-python
* torch
* torchvision
* lap

## Author

Narmada Kandikattu
