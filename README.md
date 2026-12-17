# YOLOv8 Small Object Detection – VisDrone

[![YOLOv8](https://img.shields.io/badge/Model-YOLOv8-blue)](https://github.com/ultralytics/ultralytics)
[![Dataset](https://img.shields.io/badge/Dataset-VisDrone-orange)](https://github.com/VisDrone/VisDrone-Dataset)
[![Google Colab](https://img.shields.io/badge/Platform-Google%20Colab-yellow)](https://colab.research.google.com/)

A computer vision project comparing a pretrained **YOLOv8s model** against a fine-tuned version trained on the **VisDrone2019-DET dataset**. The objective is to investigate how fine-tuning improves small object detection in challenging aerial imagery.

## Dataset

- **Dataset:** [VisDrone2019-DET](https://github.com/VisDrone/VisDrone-Dataset)
- **Classes:** 10 original object categories.
- **Training images:** 6,471
- **Validation images:** 548
- **Test images:** 1,610
- **Image size:** 640 × 640

The dataset was automatically downloaded and converted into YOLO format using Ultralytics' official `VisDrone.yaml` configuration.

For fair comparison, both models were evaluated using a common six-class label space: Person, Bicycle, Car, Motorcycle, Bus, and Truck.

## Models & Training

Two YOLOv8s models were evaluated:

1. **Baseline:** Original pretrained `yolov8s.pt` without fine-tuning.
2. **Fine-Tuned:** The same pretrained model trained on VisDrone.

**Training Configuration:**

| Parameter | Value |
|---|---|
| Architecture | YOLOv8s |
| Epochs | 50 |
| Batch Size | 16 |
| Image Size | 640 |
| Optimizer | AdamW |
| Learning Rate | 0.001 |
| Random Seed | 42 |
| GPU | NVIDIA Tesla T4 |

## Results

Both models were evaluated on the same test dataset using the common six-class evaluation pipeline.

| Metric | Baseline | Fine-Tuned |
|---|---:|---:|
| Precision | 29.2% | **55.2%** |
| Recall | 11.7% | **38.5%** |
| mAP@0.5 | 9.5% | **37.5%** |
| mAP@0.5:0.95 | 5.3% | **21.9%** |
| Inference Speed | **89.6 FPS** | 76.8 FPS |
| Small Object Recall | 3.3% | **33.3%** |

**Key Findings:**
- Fine-tuning improved mAP@0.5 from 9.5% to 37.5%.
- Small-object recall increased tenfold, from 3.3% to 33.3%.
- Precision and recall both improved significantly.
- The baseline retained slightly faster inference speed.

**Winner: Fine-Tuned YOLOv8s** — achieved substantially better detection performance on aerial imagery.

## Visual Results

![Model Comparison](outputs/comparison_graph.png)

*Baseline vs fine-tuned performance comparison.*

![Training Loss](outputs/loss_curves.png)

*Training and validation loss across 50 epochs.*

![Sample Detections](outputs/sample_detections.png)

*Example object detection results.*

## How to Train the Model

1. Open `YOLOv8_VisDrone_Baseline_vs_FineTuned.ipynb` in Google Colab.
2. Select **Runtime → Change runtime type → T4 GPU**.
3. Run all notebook cells.
4. The VisDrone dataset downloads automatically.
5. The notebook trains both models, evaluates their performance, and generates comparison graphs and results.
6. The trained model weights and evaluation outputs are saved in the `outputs/` directory.

**Estimated Training Time:** Approximately 2 hours on an NVIDIA Tesla T4 GPU.

---

## Run the Video Detection Demo

The project includes a separate video inference demo using `demo_realtime.ipynb`. It allows you to upload YOLOv8 model weights and an aerial traffic video to perform object detection.

### 1. Open the Demo Notebook

Open `demo_realtime.ipynb` in Google Colab.

### 2. Upload Model Weights and Video

**Demo Input Video:** [Download the sample aerial traffic video](https://www.youtube.com/watch?v=Y1jTEyb3wiI)

Run the upload cell. When prompted, select both files:

- **Model Weights:** `best.pt` (fine-tuned weights).
- **Input Video:** An aerial traffic/drone footage video in `.mp4`, `.mov`, `.avi`, `.mkv`, or `.webm` format.

### 3. Run Object Detection

Execute the remaining notebook cells.

The YOLOv8 model processes the uploaded video frame by frame and detects objects, displaying:

- Bounding boxes around detected objects.
- Predicted object class labels.
- Detection confidence scores.
- Real-time FPS counter.
- Number of detected objects per frame.

The demo processes up to **20 seconds** of the input video.

### 4. View and Download Results

After processing, the annotated video is displayed directly in Google Colab and automatically downloaded as:

`download.mp4`

The output video contains all detection annotations and performance information.

### Demo Requirements

The notebook automatically installs Ultralytics. OpenCV and FFmpeg are used for video processing and exporting the final result.

---

## Project Files

```text
YOLOv8-VisDrone/
├── YOLOv8_VisDrone_Baseline_vs_FineTuned.ipynb
├── demo_realtime.ipynb
├── demo_output.mp4
├── Report.pdf
├── outputs/
│   ├── best.pt
│   ├── comparison_table.csv
│   ├── training_config.json
│   ├── comparison_graph.png
│   ├── loss_curves.png
│   ├── sample_detections.png
│   └── requirements_frozen.txt
└── README.md
```

## Academic Context


This project was developed for the course **AI375 – Computer Vision** at **UMT**.
  
* ** Term:**  Spring 2025 — 4th Semester
* **Objective:** Compare pretrained and fine-tuned YOLOv8 performance, with particular emphasis on small-object detection in aerial imagery.
