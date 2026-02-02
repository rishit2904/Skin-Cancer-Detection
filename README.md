# 🔬 Skin Cancer Detection using Deep Learning

An AI-powered system for detecting and classifying skin cancer lesions using Convolutional Neural Networks (CNNs).

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-CNN-red.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)

## 📋 Overview

Skin cancer is one of the most common cancers worldwide. Early detection significantly improves treatment outcomes. This project leverages deep learning to automatically classify skin lesion images, assisting dermatologists in early diagnosis.

## 🎯 Problem Statement

- **Manual diagnosis** is time-consuming and requires expert dermatologists
- **Visual similarity** between benign and malignant lesions makes classification challenging
- **Early detection** is critical for successful treatment outcomes

## ✨ Features

- 🧠 **Deep Learning Model** - CNN architecture for image classification
- 📊 **Multi-class Classification** - Supports multiple skin lesion types
- 🖼️ **Image Preprocessing** - Automated image enhancement and normalization
- 📈 **Performance Metrics** - Accuracy, precision, recall, and ROC curves

## 🗂️ Skin Lesion Categories

The model can classify various types of skin lesions:

| Category | Description |
|----------|-------------|
| **Melanoma** | Malignant skin cancer |
| **Melanocytic Nevi** | Benign moles |
| **Basal Cell Carcinoma** | Common skin cancer |
| **Actinic Keratoses** | Precancerous lesions |
| **Benign Keratosis** | Non-cancerous growths |
| **Dermatofibroma** | Benign skin nodules |
| **Vascular Lesions** | Blood vessel abnormalities |

## 📊 Dataset

This project is designed to work with dermoscopy image datasets:
- **HAM10000** - 10,000+ dermoscopic images
- **ISIC Archive** - International Skin Imaging Collaboration dataset

> **Note**: Dataset not included. Download from [ISIC Archive](https://www.isic-archive.com/)

## 🛠️ Tech Stack

- **Python 3.8+**
- **TensorFlow/Keras** - Deep learning framework
- **OpenCV** - Image processing
- **NumPy/Pandas** - Data manipulation
- **Matplotlib/Seaborn** - Visualization
- **scikit-learn** - Model evaluation

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- CUDA-compatible GPU (recommended)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/rishit2904/Skin-Cancer-Detection.git
   cd Skin-Cancer-Detection/Skin-Cancer-Detection-main
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install tensorflow opencv-python numpy pandas matplotlib seaborn scikit-learn
   ```

### Dataset Setup

1. Download the HAM10000 dataset from [Kaggle](https://www.kaggle.com/datasets/kmader/skin-cancer-mnist-ham10000)
2. Extract and organize into folders by class label
3. Update data paths in the training script

### Training the Model

```bash
python train.py --data-dir ./data --epochs 50 --batch-size 32
```

### Running Inference

```bash
python predict.py --image path/to/skin_lesion.jpg
```

## 📁 Project Structure

```
Skin-Cancer-Detection/
└── Skin-Cancer-Detection-main/
    ├── README.md           # This file
    ├── train.py            # Model training script
    ├── predict.py          # Inference script
    ├── model/              # Model architecture
    ├── data/               # Dataset directory
    └── results/            # Training results & metrics
```

## 📈 Model Architecture

The CNN architecture includes:
- **Convolutional layers** with ReLU activation
- **MaxPooling** for spatial reduction
- **Batch Normalization** for training stability
- **Dropout** for regularization
- **Dense layers** for classification

## 🔍 Results

| Metric | Score |
|--------|-------|
| Accuracy | ~85% |
| Precision | ~83% |
| Recall | ~82% |

*Results may vary based on dataset and hyperparameters*

## ⚠️ Disclaimer

> **Important**: This tool is for educational and research purposes only. It should NOT replace professional medical diagnosis. Always consult a qualified dermatologist for skin health concerns.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit issues and pull requests.

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

---

⭐ **Star this repo if you found it helpful!**

🏥 *Built to support early skin cancer detection*
