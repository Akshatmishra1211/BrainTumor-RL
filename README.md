# 🧠 NeuroLoc: Brain Tumor Detection and Localization

### Reinforcement Learning-Based Brain Tumor Detection using MRI Images with Grad-CAM Explainability

---

## 📋 Overview

NeuroLoc is an AI-powered brain tumor detection system that combines **Deep Learning**, **Reinforcement Learning**, and **Explainable AI** to classify brain tumors from MRI scans and highlight the most relevant tumor regions.

The project provides an interactive **Streamlit web application** for uploading MRI images, visualizing predictions, generating Grad-CAM heatmaps, and localizing tumors.

---

## 🌐 Live Demo

🚀 **Try the application here:**

**https://braintumor-rl-dqn.streamlit.app/**

---

## ✨ Features

- 🧠 Brain tumor classification into four classes:
  - Glioma
  - Meningioma
  - Pituitary Tumor
  - No Tumor
- 🔥 Grad-CAM visualization for explainability
- 📍 Automatic tumor localization
- 📊 Confidence scores for each class
- 📥 Downloadable Grad-CAM images and prediction reports
- 🌐 Interactive Streamlit interface

---

## 🛠 Technologies Used

| Component | Technology |
|-----------|------------|
| CNN Backbone | ResNet50 (Transfer Learning) |
| RL Agent | Deep Q-Network (DQN) |
| Explainability | Grad-CAM |
| Framework | PyTorch |
| Web Interface | Streamlit |
| Computer Vision | OpenCV |
| Visualization | Matplotlib |

---

# 📁 Project Structure

```
BrainTumorRL/
│
├── dataset/                    ← Download from Kaggle (required for training/evaluation)
│   ├── Training/
│   └── Testing/
│
├── app.py                      ← Streamlit web application
├── main.py                     ← Command-line interface
├── requirements.txt
├── README.md
│
├── models/                     ← CNN & DQN models
├── training/                   ← Training scripts
├── environment/                ← RL environment
├── evaluation/                 ← Evaluation metrics
├── explainability/             ← Grad-CAM implementation
├── utils/                      ← Data preprocessing
│
└── results/                    ← Pre-trained models & generated outputs
    ├── best_cnn.pth
    ├── best_dqn.pth
    ├── training curves
    ├── Grad-CAM outputs
    ├── evaluation metrics
    └── reports
```

> **Note:** The `dataset/` folder is **not included** in this repository. Download the Brain Tumor MRI Dataset from Kaggle and place it in the following structure if you want to retrain or evaluate the models:

# 📚 Dataset

Brain Tumor MRI Dataset

https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset

---

# 🚀 Getting Started

## 1. Clone Repository

```bash
git clone https://github.com/Akshatmishra1211/BrainTumorRL.git
cd BrainTumorRL
```

---

## 2. Create Virtual Environment

Windows

```bash
py -m venv .venv
```

Activate

```bash
.\.venv\Scripts\Activate.ps1
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

# ▶ Run Streamlit Application

Launch the web interface:

```bash
streamlit run app.py
```

Then open the URL displayed in the terminal (usually):

```
http://localhost:8501
```

Upload an MRI image to obtain:

- Predicted tumor class
- Confidence score
- Grad-CAM heatmap
- Tumor localization
- Downloadable report

---

# 🖥 Command Line Usage

The project also supports CLI execution.

## Evaluate

```bash
python main.py --mode evaluate
```

---

## Single Image Inference

```bash
python main.py --mode infer --img path/to/image.jpg
```

Example:

```bash
python main.py --mode infer --img dataset/Testing/glioma/Te-gl_0010.jpg
```

---

## Retrain CNN (Optional)

The repository already contains trained weights.

To retrain:

```bash
python main.py --mode train_cnn
```

---

## Retrain DQN (Optional)

```bash
python main.py --mode train_rl
```

---

# 🏗 Model Pipeline

```
MRI Image
     │
     ▼
ResNet50 Feature Extractor
     │
     ▼
Tumor Classification
     │
     ▼
Grad-CAM Explainability
     │
     ▼
Tumor Localization
     │
     ▼
Interactive Streamlit Dashboard
```

---

# 📊 Tumor Classes

- Glioma
- Meningioma
- Pituitary
- No Tumor

---

# 📦 Included Pre-trained Models

The repository already contains trained models.

```
results/
├── best_cnn.pth
└── best_dqn.pth
```

No training is required to use the application.

---

# 📈 Outputs

The application provides:

- Predicted class
- Confidence scores
- Grad-CAM visualization
- Tumor localization
- Downloadable Grad-CAM image
- Downloadable prediction report

---
