# Helmet Violation Detection with License Plate Recognition

## Overview

Helmet Violation Detection with License Plate Recognition is a computer vision system that automatically identifies motorcyclists riding without helmets, tracks violating vehicles, and extracts their license plate numbers from video footage. The project combines **YOLO-based object detection**, **object tracking**, and **PaddleOCR** to produce an annotated output video along with a structured record of detected license plates.

---

## Features

* Detects motorcycles and riders using **YOLO**.
* Identifies helmet violations in video streams.
* Tracks detected violators across consecutive frames.
* Detects and extracts vehicle license plates.
* Recognizes license plate text using **PaddleOCR**.
* Generates an annotated output video with bounding boxes and recognized plate numbers.
* Stores detected license plate numbers in a structured text file for further analysis.

---

## Tech Stack

* Python
* YOLO
* OpenCV
* PaddleOCR
* PyTorch
* NumPy
* Pillow
* Matplotlib

---

## Project Structure

```text
Helmet-Violations/
│
├── img/                        # Sample images
├── output/                     # Output files
├── videos/                     # Input videos
├── yolo-weights/               # YOLO model weights
├── main.py                     # Main detection pipeline
├── helmet-violations.ipynb     # Training notebook
├── requirements.txt            # Project dependencies
└── README.md
```

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/balasiva2006/Automated-Helmet-Detection-License-Plate-Recognition.git

cd Automated-Helmet-Detection-License-Plate-Recognition
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Install PaddleOCR

```bash
pip install paddleocr
```

### 4. Download YOLO Weights

Place the trained model (`best.pt`) inside the `yolo-weights/` directory.

---

## Usage

1. Place the input video inside the `videos/` folder.
2. Run the detection pipeline:

```bash
python main.py
```

---

## Output

After execution, the project generates:

* **Annotated Video**

  * Bounding boxes around violating riders.
  * Displayed license plate numbers.

* **License Plate Records**

```
Detected Plate Numbers

KL09AQ3439
KL09AQ3439
```

The recognized license plates are stored in:

```
output/plate_numbers.txt
```

---

## Detection Pipeline

```
Input Video
      │
      ▼
YOLO Vehicle & Helmet Detection
      │
      ▼
Object Tracking
      │
      ▼
License Plate Detection
      │
      ▼
PaddleOCR Text Recognition
      │
      ▼
Annotated Video + Plate Numbers
```

---

## Future Improvements

* Real-time CCTV monitoring.
* Multi-camera support.
* Vehicle speed estimation.
* Violation database integration.
* Web dashboard for analytics and reports.
* Higher OCR robustness under low-light and motion blur conditions.

---

## Results

The system automatically:

* Detects helmet violations.
* Tracks violating vehicles.
* Recognizes license plate numbers.
* Produces an annotated output video.
* Saves recognized license plates for further processing.

---

## Contributing

Contributions are welcome. Feel free to fork the repository, create a feature branch, and submit a pull request.

---

## License

This project is released under the MIT License.
