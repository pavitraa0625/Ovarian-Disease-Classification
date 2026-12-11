# 🩺 Ovarian Disease Classification Using YOLO

### Comparative Analysis of YOLOv8, YOLOv11 and YOLOv12 for Ultrasound Image Classification

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Deep Learning](https://img.shields.io/badge/Domain-Deep%20Learning-orange)
![Computer Vision](https://img.shields.io/badge/Computer%20Vision-YOLO-green)
![Jupyter](https://img.shields.io/badge/Platform-Jupyter%20Notebook-orange?logo=jupyter)

## 📌 Project Overview

Ovarian diseases can present different characteristics in ultrasound images, making accurate image classification an important research problem.

This project presents a comparative study of three YOLO-based deep learning classification architectures: YOLOv8-cls, YOLOv11-cls and YOLOv12-cls.

The models are evaluated using the MMOTU (Multi-Modality Ovarian Tumor Ultrasound) dataset to investigate their performance in multi-class ovarian disease classification.

The study focuses on image preprocessing, model training, evaluation and comparative performance analysis.

## 🎯 Project Objectives

- Develop deep learning models for multi-class ovarian disease classification.
- Implement YOLOv8, YOLOv11 and YOLOv12 classification architectures.
- Apply image preprocessing and augmentation techniques.
- Evaluate models using multiple classification metrics.
- Compare model performance under identical experimental conditions.
- Identify the best-performing model among the evaluated architectures.

## 📂 Dataset

**MMOTU – Multi-Modality Ovarian Tumor Ultrasound Dataset**

| Dataset Attribute | Details |
|---|---|
| Total Images | 1,416 |
| Number of Classes | 7 |
| Image Type | Ultrasound |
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

The following preprocessing and augmentation techniques were applied:

- Image resizing to 224 × 224 pixels.
- Grayscale-to-RGB conversion.
- Stratified train-validation-test splitting.
- Image rotation.
- Horizontal flipping.
- Vertical flipping.
- Brightness adjustment.
- Noise addition.

These techniques were used to prepare the ultrasound images for model training and evaluation.

## 🧠 Models Implemented

### 1. YOLOv8 Classification
Implemented as one of the baseline architectures for evaluating multi-class ovarian disease classification.

### 2. YOLOv11 Classification
Evaluated to investigate improvements in classification performance compared with the other architectures.

### 3. YOLOv12 Classification
Included in the comparative study to analyze its classification performance on the MMOTU dataset.

## 📊 Experimental Results

The models were evaluated using:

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
| **YOLOv11-cls** | **77.08%** |
| YOLOv12-cls | 53.47% |

### Key Findings

- YOLOv11-cls achieved the highest reported test accuracy of 77.08%.
- YOLOv8-cls achieved a test accuracy of 70.14%.
- YOLOv12-cls achieved a test accuracy of 53.47%.
- YOLOv11-cls demonstrated the best performance among the three evaluated architectures.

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

| Technology | Purpose |
|---|---|
| Python | Model development |
| YOLOv8 | Image classification |
| YOLOv11 | Image classification |
| YOLOv12 | Image classification |
| Deep Learning | Model training |
| Computer Vision | Ultrasound image analysis |
| Jupyter Notebook | Experimentation and evaluation |
| MMOTU Dataset | Dataset for classification |

## 🚀 Getting Started

### Prerequisites

- Python 3.x
- Jupyter Notebook or Google Colab
- Required Python dependencies
- MMOTU dataset

### Clone the Repository

```bash
git clone https://github.com/pavitraa0625/Ovarian-Disease-Classification.git
cd Ovarian-Disease-Classification
```

### Run the Notebooks

Open the notebooks using Jupyter Notebook or Google Colab.

Recommended order:

1. `v8_model.ipynb`
2. `yolov11_and_12_models_.ipynb`
3. `evaluation_metrics_of_all_splits_.ipynb`
4. `Results_yolo.ipynb`

Configure the dataset paths and required dependencies in the notebooks before execution.

## 📄 Research Documentation

The repository includes the accompanying research paper:

`Ovarian_Disease_Classification.pdf`

It documents the comparative study of YOLO-based architectures for multi-class ovarian disease classification.

## 👩‍💻 Project Authors

This collaborative project was developed by:

- M. Sai Meghana
- K. L. Anvitha
- P. Pavitra Kumari
- B. Saranya Devi

## ⚠️ Disclaimer

This project is intended for academic and research purposes only. The reported experimental results are not a substitute for clinical validation, professional medical evaluation or diagnosis.

---

**Ovarian Disease Classification Using YOLO | Deep Learning • Computer Vision • Medical Image Analysis**
