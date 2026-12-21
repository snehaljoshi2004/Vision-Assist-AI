# VisionAid: Real-Time Assistance for Visually Impaired People

A real-time assistant that uses a single webcam to help visually impaired people move around safely. It detects objects, estimates how far away they are, counts stairs from a depth map, and speaks warnings when something is close. Everything runs on the user's own computer, without internet after the first start.

Built as a B.Tech seminar project at IITRAM Ahmedabad by Snehal Joshi and Anjali Singh, under Dr. Prasun Chandra Tripathi. It builds on the paper *AI-SenseVision: A Low-Cost Artificial-Intelligence-Based Robust and Real-Time Assistance for Visually Impaired People* (IEEE Transactions on Human-Machine Systems, 2024), with these changes:

| Part | AI-SenseVision paper | This project |
|---|---|---|
| Object detection | YOLOv3 | YOLO11n |
| Depth | Ultrasonic sensor | MiDaS depth estimation from the camera image |
| Stair detection | RGB-D camera | Depth map from a normal webcam |
| Hardware | Camera and sensors | A single webcam |

### Results of the AI-SenseVision paper (the starting point)

The paper's YOLOv3 system, which this project upgrades, reported these results on COCO plus 15 extra classes:

| Model | mAP (threshold 0.3) | mAR (threshold 0.3) | F1 (threshold 0.3) |
|---|---|---|---|
| RetinaNet | 75.73% | 76.84% | 76.28% |
| MobileNet | 76.39% | 77.06% | 76.72% |
| Faster R-CNN | 78.36% | 78.23% | 78.29% |
| SSD | 80.32% | 79.41% | 79.86% |
| **AI-SenseVision (YOLOv3)** | **83.44%** | **84.52%** | **83.97%** |

The paper reports 0.3 s per frame for detection and 0.4 s to speak the result. This project replaces YOLOv3 with YOLO11n, which reaches 39.5 mAP50-95 on COCO with only 2.6M parameters and 56 ms per image on a CPU (Ultralytics' published figures).

## Features

- **Two modes**, chosen at start:
  - **Assistive mode**: detects the 80 everyday object classes of the COCO dataset (people, cars, chairs, bottles...)
  - **Custom mode**: a YOLO11n model fine-tuned to also detect **stairs** and **pens**
- **Distance estimation from one camera**: the camera's focal length is calibrated once from an object of known size (a bottle at 1 m); after that, the distance to each object is estimated from its height in the image
- **Depth estimation** with MiDaS (small), which predicts how far every pixel is from a single image
- **Stair counting**: edges are found in the depth map and horizontal lines are counted as steps
- **Spoken warnings** with offline text-to-speech (pyttsx3), at most once every 2 seconds so the user isn't flooded
- Runs on an NVIDIA GPU when available, otherwise on the CPU

## How it works

```
Webcam frame
  → YOLO11n: what is in the frame, and where
  → distance from the object's height in the image
  → MiDaS depth map → stair edges → number of steps
  → spoken warning if an object is close
```

## Model training

- **Base model:** YOLO11n (2.6M parameters), pretrained on COCO
- **Added classes:** stairs (984 images) and pens (956 images), from Roboflow datasets
- **Training:** 640 × 640 images, fine-tuned on the merged dataset

## Results

| Stair detection | Pen detection |
|---|---|
| <img src="results/staircase_output.png" width="380"/> | <img src="results/pen_output.png" width="380"/> |

| Depth map of stairs (MiDaS) | Person detection with depth |
|---|---|
| <img src="results/stair_depth.jpg" width="380"/> | <img src="results/depthmap_person_detection.png" width="380"/> |

## Installation

Needs Python 3.8 or newer and a webcam.

```bash
git clone https://github.com/snehaljoshi2004/Vision-Assist-AI.git
cd Vision-Assist-AI
pip install -r requirements.txt
python main.py
```

The YOLO11n and MiDaS models are downloaded automatically the first time.

## Usage

1. Run `python main.py`.
2. Choose a mode: `1` for Custom mode (stairs and pens), `2` for Assistive mode (COCO objects).
3. Allow access to the webcam.
4. Listen to the spoken warnings. Press `q` to quit.

## Project Structure

```
Vision-Assist-AI/
├── main.py                       chooses the mode
├── src/
│   ├── modes/                    assistive_mode.py, custom_mode.py
│   ├── detection/                COCO detection and distance; custom model training
│   ├── depth/                    MiDaS depth estimation, stair counting
│   └── audio/                    text-to-speech and warning timing
├── data/data.yaml                dataset configuration for training
├── results/                      example outputs
└── requirements.txt
```

## Datasets

- COCO: https://cocodataset.org/
- Stairs: https://universe.roboflow.com/university-7legb/staircase-detection-jnjoz
- Pens: https://universe.roboflow.com/dddd-aitpc/pen-kkqzs

## Limitations

- Distances are estimates based on typical object sizes, so they are less accurate for objects much larger or smaller than usual.
- With fewer than 1,000 images each, the added stair and pen classes are detected less reliably than the COCO classes.
- Stair counting works best when the stairs face the camera.
