# CIFAR-10-Image-Classification-with-CNN-Transfer-Learning
## **Overview**
Built and compared three deep learning models on the CIFAR-10 dataset:
- Custom CNN
- CNN with Data Augmentation
- Transfer Learning using ResNet50
## **Models Built**
## 1. **Basic CNN**
- Layers: Conv2D, BatchNorm, MaxPooling, Dropout, Dense
- Optimizer: Adam
- Accuracy: **81% (train)** / **83% (val)**
## 2. **CNN with Data Augmentation**
- Added horizontal flip, zoom, rotation
- Accuracy: **69% (train)** / **74% (val)**
- Less overfitting, better generalization
## 3. **Transfer Learning with ResNet50**
- Used pretrained weights from ImageNet
- Input size mismatch (32x32 instead of 224x224)
- Accuracy stuck at **~10%** (like random guessing)
## **Evaluation**
- Used accuracy/loss graphs to monitor training
- Confusion matrix and classification report showed transfer model
