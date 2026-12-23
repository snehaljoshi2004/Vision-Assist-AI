# VisionAid: Real-Time Assistance for Visually Impaired People

A computer vision project that uses a single webcam to help visually impaired people understand what is around them. It detects everyday objects, estimates how far away they are, and speaks the result aloud. It also includes separate modules for depth estimation and stair counting, and a script for training the detector on two extra classes: stairs and pens.

Built as a B.Tech seminar project at IITRAM Ahmedabad by **Snehal Joshi and Anjali Singh**, supervised by Dr. Prasun Chandra Tripathi.

The starting point was the paper *AI-SenseVision: A Low-Cost Artificial-Intelligence-Based Robust and Real-Time Assistance for Visually Impaired People* (IEEE Transactions on Human-Machine Systems, 2024). The project explores these changes to earlier work:

| Part | Earlier work | This project |
|---|---|---|
| Object detection | YOLOv3 | YOLO11n |
| Depth | Ultrasonic sensor | MiDaS depth estimation from the camera image |
| Stair detection | RGB-D camera | Depth map from a normal RGB image |

## Features

**Live webcam assistant**

- Detects the 80 everyday object classes of the COCO dataset with YOLO11n
- Estimates distance from the object's height in the image, for six objects of known typical size: person, bicycle, car, motorcycle, chair and bottle
- Speaks each of these objects and its distance with offline text-to-speech (pyttsx3), about every 2 seconds at most
- Uses an NVIDIA GPU when available, otherwise the CPU

**Separate modules, not yet connected to the live assistant**

- **Depth estimation** with MiDaS (small), which predicts relative depth from a single image
- **Stair counting** from the edges in a depth map
- **Training script** for fine-tuning YOLO11n on custom classes

## How it works

```
Live assistant
  webcam frame → YOLO11n → distance from object height → spoken warning

Stair counting (separate)
  image → MiDaS depth map → edge detection → number of steps
```

The distance calculation needs the camera's focal length. It starts from a default value and adjusts itself the first time a bottle is seen, assuming the bottle is 0.3 m tall and 1 m away.

## Results

Results from our seminar report and presentation:

| What was tested | Result |
|---|---|
| Stairs and pen detection, both classes together | **F1 score 0.86** at a confidence threshold of 0.412 |
| Model trained on merged COCO, stairs and pen data, all classes | **mAP@0.5 of 0.540** |
| Stair counting on one example image | 8 stairs detected |

**Training setup:** YOLO11n, 640 × 640 images, 50 epochs on COCO merged with 984 stair images and 956 pen images. In early runs the new classes underfitted, because there were too few well-labelled images of them.

| Stair detection | Pen detection |
|---|---|
| <img src="results/staircase_output.png" width="380"/> | <img src="results/pen_output.png" width="380"/> |

Pens appear as "bulpoint", the label used in the pen dataset.

| Depth map of stairs (MiDaS) | Depth maps of people (MiDaS) |
|---|---|
| <img src="results/stair_depth.jpg" width="380"/> | <img src="results/depthmap_person_detection.png" width="380"/> |

For reference, the original AI-SenseVision paper reports 83.44% mAP for its own YOLOv3 system. That was measured on a different dataset and at a different threshold, so it can't be compared directly with the numbers above.

## Installation

Needs Python 3.8 or newer and a webcam.

```bash
git clone https://github.com/snehaljoshi2004/Vision-Assist-AI.git
cd Vision-Assist-AI
pip install -r requirements.txt
```

The depth module also needs `pip install timm`.

## Usage

Run the live assistant from the project folder:

```bash
python -m src.detection.coco_detection
```

The YOLO11n model is downloaded the first time; after that it runs without internet. Press `q` in the video window to quit.

To train on your own classes, set the model and dataset paths in `src/detection/custom_detection.py`, then run:

```bash
python -m src.detection.custom_detection
```

## Project Structure

```
Vision-Assist-AI/
├── main.py                       mode menu (in progress; use the commands above)
├── src/
│   ├── detection/                live COCO detection and distance; custom training script
│   ├── depth/                    MiDaS depth estimation, stair counting
│   ├── audio/                    text-to-speech and warning-timing helpers
│   └── modes/                    entry points used by main.py
├── data/data.yaml                COCO class configuration
├── results/                      example outputs
└── requirements.txt
```

## Datasets

- COCO: https://cocodataset.org/
- Stairs: https://universe.roboflow.com/university-7legb/staircase-detection-jnjoz
- Pens: https://universe.roboflow.com/dddd-aitpc/pen-kkqzs

## Limitations

- Distances are estimates based on typical object sizes, so they are less accurate for objects much larger or smaller than usual.
- MiDaS gives relative depth (nearer or farther), not distance in metres.
- Stair counting has only been shown on an example image, and works best when the stairs face the camera.
- This is a student prototype and should not be relied on for safe navigation.
