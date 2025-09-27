# Malaria Cell Image Classification
This project classifies malaria-infected cells using CNNs and transfer learning.

## Dataset
Download from [Kaggle](https://www.kaggle.com/iarunava/cell-images-for-detecting-malaria) and extract into `data/` 
folder.


## Results
- Scratch CNN: 95.26% test accuracy
- VGG16 Transfer Learning: 90.51% test accuracy

## Requirements
Install dependencies:

## Organize data directory:
data/
  cell_images/
    train/
      parasitized/
      uninfected/
    test/
      parasitized/
      uninfected/


medical-malaria-classification/
├── models/                 # Saved model checkpoints
├── results/               # Evaluation metrics and reports
├── plots/                 # Visualization outputs
├── data/                  # Dataset directory
└── requirements.txt       # Dependencies


# Medical Image Classification for Malaria Detection using Deep Learning
## Project Overview

This project implements a comprehensive deep learning solution for automated malaria detection from blood cell images using Convolutional Neural Networks (CNNs) and transfer learning techniques. The system classifies cell images as either parasitized (malaria-infected) or uninfected, providing a potential tool to assist healthcare professionals in rapid malaria diagnosis.

## 🚀 Key Features
### Advanced Model Architectures
* **Custom CNN Model**: Built from scratch with optimized architecture for medical image analysis

* **Transfer Learning**: Utilizes pre-trained models (VGG16, ResNet50) with fine-tuning capabilities

* **Multi-Scale Processing**: Different image sizes optimized for each model type (64x64 for CNN, 224x224 for transfer learning)

### Robust Training Pipeline
* **Data Augmentation**: Comprehensive image transformations to improve model generalization

* **Learning Rate Optimization**: Automated learning rate range testing and adaptive scheduling

* **Early Stopping & Checkpointing**: Prevents overfitting and saves best performing models

* **Progressive Fine-tuning**: Strategic layer unfreezing with reduced learning rates

### Comprehensive Evaluation
* **Multiple Metrics**: Accuracy, Precision, Recall, F1-score, and AUC-ROC analysis

* **Visual Analytics**: Confusion matrices, ROC curves, and training history visualization

* **Model Comparison**: Side-by-side performance analysis of different architectures

## 📊 Technical Implementation
### Data Processing
* Automated data pipeline with configurable parameters

* Balanced dataset handling with proper train/validation/test splits

* Real-time data augmentation during training

## Model Architecture
### CNN Model:

* Multiple convolutional blocks with batch normalization

* Global average pooling for reduced parameters

* Dropout layers for regularization

### Transfer Learning:

* Pre-trained on ImageNet with custom classifier head

* Flexible base model selection (VGG16, ResNet50, EfficientNetB0)

* Gradual unfreezing during fine-tuning phase

### Performance Optimization
* Adaptive learning rate scheduling with ReduceLROnPlateau

* Comprehensive callback system for training monitoring

* Memory-efficient data generators for large datasets

### 🏥 Medical Relevance
* This project addresses critical challenges in medical imaging:

* **Early Detection**: Potential for rapid malaria screening in resource-limited settings

* **Consistency**: Reduces human error in manual microscopy examination

* **Scalability**: Can be deployed in telemedicine applications

* **Research Foundation**: Provides baseline for other medical image classification tasks