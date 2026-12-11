# 🩺 Ovarian Disease Classification Using YOLO

### A Comparative Deep Learning Study for Multi-Class Ovarian Disease Classification Using Ultrasound Images

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)](https://www.python.org/)
[![Deep Learning](https://img.shields.io/badge/Domain-Deep%20Learning-orange)]()
[![Computer Vision](https://img.shields.io/badge/Computer%20Vision-YOLO-green)]()
[![Jupyter](https://img.shields.io/badge/Platform-Jupyter%20Notebook-orange?logo=jupyter)]()

## 📌 Project Overview

This project presents a comparative study of YOLO-based deep learning architectures for multi-class ovarian disease classification using ultrasound images.

The study evaluates three classification models:

- YOLOv8-cls
- YOLOv11-cls
- YOLOv12-cls

All three architectures are evaluated using the MMOTU (Multi-Modality Ovarian Tumor Ultrasound) dataset under identical experimental conditions.

The primary objective is to compare model performance and identify the most effective architecture among the evaluated models.

## 🎯 Objectives

- Develop deep learning models for multi-class ovarian disease classification.
- Compare YOLOv8, YOLOv11 and YOLOv12 classification architectures.
- Apply image preprocessing and data augmentation techniques.
- Evaluate model performance using multiple classification metrics.
- Analyze experimental results to identify the best-performing model.

## 📂 Dataset

**MMOTU – Multi-Modality Ovarian Tumor Ultrasound Dataset**

| Dataset Information | Details |
|---|---|
| Total Images | 1,416 |
| Number of Classes | 7 |
| Image Type | Ultrasound Images |
| Image Resolution | 224 × 224 pixels |

### Classification Categories

1. Normal Ovary
2. Teratoma
3. Chocolate Cyst
4. Simple Cyst
5. Theca Cell Tumor
6. Serous Cystadenoma
7. Mucinous Cystadenoma

## ⚙️ Data Preprocessing

The following preprocessing and augmentation techniques were used:

- Image resizing to 224 × 224 pixels.
- Grayscale-to-RGB conversion.
- Stratified train-validation-test splitting.
- Rotation.
- Horizontal flipping.
- Vertical flipping.
- Brightness adjustment.
- Noise addition.

## 🧠 Models Evaluated

### 1. YOLOv8 Classification
A YOLO-based image classification architecture used as one of the baseline models.

### 2. YOLOv11 Classification
Evaluated to compare classification performance against YOLOv8.

### 3. YOLOv12 Classification
Included in the comparative evaluation to analyze its performance on the dataset.

## 📊 Model Performance

The models were evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- PR-AUC

### Test Accuracy Comparison

| Model | Test Accuracy |
|---|---:|
| YOLOv8-cls | 70.14% |
| YOLOv11-cls | **77.08%** |
| YOLOv12-cls | 53.47% |

### Key Finding

YOLOv11-cls achieved the highest reported test accuracy of **77.08%**, outperforming YOLOv8-cls and YOLOv12-cls in the reported comparison.

This makes YOLOv11-cls the best-performing architecture among the three models evaluated in this experiment.

## 📁 Repository Structure

```text
Ovarian-Disease-Classification/
│
├── Ovarian_Disease_Classification.pdf
│
├── v8_model.ipynb
│
├── yolov11_and_12_models_.ipynb
│
├── evaluation_metrics_of_all_splits_.ipynb
│
├── Results_yolo.ipynb
│
└── README.md
```

## 🛠️ Technologies Used

| Technology | Application |
|---|---|
| Python | Programming language |
| YOLOv8 | Image classification |
| YOLOv11 | Image classification |
| YOLOv12 | Image classification |
| Jupyter Notebook | Model development and experimentation |
| Deep Learning | Model training and evaluation |
| Computer Vision | Ultrasound image analysis |
| MMOTU Dataset | Model training and evaluation |

## ▶️ Getting Started

### Prerequisites

- Python
- Jupyter Notebook or Google Colab
- Access to the MMOTU dataset
- Required YOLO and deep learning dependencies

### Clone the Repository

```bash
git clone https://github.com/pavitraa0625/Ovarian-Disease-Classification.git
cd Ovarian-Disease-Classification
```

### Run the Notebooks

Open the notebooks using Jupyter Notebook or Google Colab.

Recommended execution order:

1. `v8_model.ipynb`
2. `yolov11_and_12_models_.ipynb`
3. `evaluation_metrics_of_all_splits_.ipynb`
4. `Results_yolo.ipynb`

Configure the dataset paths and dependencies according to your execution environment before running the notebooks.

## 📄 Research Publication

**Title:** A Comparative Study of YOLO-Based Models for Multi-Class Ovarian Disease Classification

The accompanying research paper discusses the comparative evaluation of YOLO-based classification architectures using ovarian ultrasound imaging.

Refer to `Ovarian_Disease_Classification.pdf` for the research documentation.

## 👩‍💻 Project Authors

This is a collaborative research project developed by:

- M. Sai Meghana
- K. L. Anvitha
- P. Pavitra Kumari
- B. Saranya Devi

## ⚠️ Disclaimer

This project is intended for academic and research purposes only. The experimental results do not establish clinical diagnostic accuracy. The models are not intended to replace professional medical evaluation or clinical diagnosis.

---

**Keywords:** Ovarian Disease Classification | YOLO | Deep Learning | Computer Vision | Medical Image Analysis | Ultrasound Imaging | MMOTU Dataset
