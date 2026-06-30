# 🗑️ Garbage Detection using YOLOv8l

An AI-powered garbage detection system built using **YOLOv8l** and trained on a custom garbage dataset. This project automatically prepares the dataset, trains a deep learning object detection model, evaluates its performance, performs inference on unseen images, and exports the trained model for deployment.

---

# 📌 Project Overview

Improper waste disposal is a major environmental concern that affects public health and urban cleanliness. This project leverages **Computer Vision** and **YOLOv8** to automatically detect garbage in images, enabling applications such as smart waste management, environmental monitoring, and autonomous cleanup systems.

The notebook implements a complete end-to-end object detection pipeline.

---

# 🚀 Features

- ✅ Automatic dataset preparation
- ✅ Train / Validation / Test dataset split
- ✅ YOLOv8l object detection training
- ✅ AdamW optimizer
- ✅ Cosine Learning Rate Scheduler
- ✅ Data augmentation
- ✅ Automatic model evaluation
- ✅ Test-Time Augmentation (TTA)
- ✅ Prediction visualization
- ✅ ONNX model export
- ✅ Export trained weights (`best.pt`)

---

# 🛠️ Tech Stack

- Python
- PyTorch
- Ultralytics YOLOv8
- OpenCV
- NumPy
- Matplotlib
- YAML
- Kaggle Notebook

---

# 📂 Project Structure

```
garbage-detection/
│
├── garbage-detection.ipynb
├── data.yaml
├── runs/
│   └── garbage_v2_l/
│       └── weights/
│           ├── best.pt
│           ├── last.pt
│           └── best.onnx
├── predictions/
├── training_curves.png
└── README.md
```

---

# 📊 Dataset

| Item | Value |
|------|-------|
| Classes | 1 (Garbage) |
| Total Images | **241** |
| Training Images | **192** |
| Validation Images | **36** |
| Test Images | **13** |

---

# ⚙️ Training Configuration

| Parameter | Value |
|-----------|--------|
| Model | YOLOv8l |
| Epochs | 300 |
| Image Size | 640 × 640 |
| Batch Size | 4 |
| Optimizer | AdamW |
| Initial Learning Rate | 0.001 |
| Warmup Epochs | 5 |
| Scheduler | Cosine LR |
| Early Stopping | Patience = 80 |

---

# 📈 Model Performance

### Final Test Results (with Test-Time Augmentation)

| Metric | Score |
|--------|-------:|
| **Precision** | **66.37%** |
| **Recall** | **59.13%** |
| **mAP@50** | **65.26%** |
| **mAP@50-95** | **37.25%** |

### Test Dataset

- **Images:** 13
- **Annotated Garbage Objects:** 257

---

# 🖼️ Prediction Results

The model detects garbage in unseen images and outputs:

- Bounding boxes
- Confidence scores
- Garbage object localization

Example inference flow:

```
Input Image
      ↓
YOLOv8l Detection
      ↓
Bounding Boxes + Confidence Scores
```

---

# 💾 Exported Models

After training, the notebook exports:

```
best.pt
best.onnx
```

These models are ready for:

- Real-time inference
- Web applications
- Mobile deployment
- Edge AI devices

---

# ▶️ Running the Project

### Clone the repository

```bash
git clone https://github.com/yourusername/garbage-detection.git
```

### Install dependencies

```bash
pip install ultralytics
```

### Open the notebook

```
garbage-detection.ipynb
```

### Run all cells

The notebook automatically:

- Prepares the dataset
- Creates train/validation/test splits
- Trains the YOLOv8l model
- Evaluates the model
- Performs inference
- Exports the trained model

---

# 📌 Applications

- Smart Waste Management
- Smart Cities
- Environmental Monitoring
- Municipal Waste Inspection
- Autonomous Cleaning Robots
- Public Area Surveillance

---

# 🔮 Future Improvements

- Multi-class garbage detection
- Real-time webcam detection
- Drone-based waste monitoring
- GPS-based garbage mapping
- Mobile application integration
- TensorRT optimization
- Cloud deployment

---

# 👨‍💻 Author

**Vishal**

AI • Computer Vision • Deep Learning Enthusiast

---

# ⭐ Support

If you found this project useful, please consider giving it a **⭐ Star** on GitHub.

Your support helps improve the project and encourages future development.
