# Image Segmentation with U-Net

## Deep Learning Specialization - Convolutional Neural Networks Course

### Programming Assignment: Week 3 - Image Segmentation

**Student:** Taha Bayati  
**Course:** Deep Learning Specialization - Convolutional Neural Networks  
**Institution:** DeepLearning.AI (Coursera)  
**Assignment:** Week 3 - Image Segmentation with U-Net  
**Date:** January 2025

---

## Assignment Overview

This project implements a U-Net architecture for semantic image segmentation on the CARLA self-driving car dataset. The assignment demonstrates understanding of advanced CNN architectures, specifically the U-Net model, and its application to pixel-wise classification tasks.

### Learning Objectives

By completing this assignment, I have demonstrated the ability to:

1. **Build a complete U-Net architecture** from scratch using TensorFlow/Keras
2. **Understand the difference between regular CNNs and U-Net** architectures
3. **Implement semantic image segmentation** on real-world autonomous driving data
4. **Apply sparse categorical crossentropy** for pixel-wise multi-class prediction
5. **Handle skip connections** and understand their role in preventing information loss
6. **Preprocess and visualize** segmentation datasets effectively

### Technical Implementation

#### Dataset

- **Source:** CARLA self-driving car dataset
- **Images:** RGB camera images from autonomous vehicle simulations
- **Masks:** 23-class semantic segmentation masks
- **Resolution:** 96x128 pixels (resized from original 480x640)

#### Model Architecture

- **Type:** U-Net with encoder-decoder structure
- **Total Layers:** 23 convolutional layers
- **Skip Connections:** Implemented between encoder and decoder blocks
- **Loss Function:** Sparse Categorical Crossentropy
- **Optimizer:** Adam
- **Training:** 40 epochs with batch size 32

#### Key Features Implemented

- Encoder (downsampling) blocks with dropout regularization
- Decoder (upsampling) blocks with skip connections
- Proper data preprocessing and augmentation
- Model compilation with appropriate loss function
- Training loop with progress monitoring
- Prediction visualization and evaluation

### Results Summary

The trained U-Net model achieved:

- **Final Training Accuracy:** ~85% (after 40 epochs)
- **Loss Reduction:** From 2.54 to ~0.41
- **Successful Segmentation:** Clear object boundaries and class predictions
- **Model Convergence:** Stable training with consistent improvement

### Key Insights and Challenges

#### What I Learned:

1. **Skip Connections are Crucial:** They prevent information loss during downsampling and help maintain fine-grained details
2. **Data Preprocessing Matters:** Proper normalization and resizing significantly impact model performance
3. **Architecture Design:** The symmetric encoder-decoder structure is essential for effective segmentation
4. **Loss Function Choice:** Sparse categorical crossentropy is more efficient than one-hot encoding for multi-class segmentation

#### Challenges Faced:

1. **Memory Management:** Large feature maps required careful batch size optimization
2. **Skip Connection Implementation:** Ensuring proper tensor concatenation and dimension matching
3. **Model Convergence:** Balancing learning rate and regularization to achieve stable training
4. **Visualization:** Creating clear comparisons between input, ground truth, and predictions

### Project Structure

```
Image-Segmentation-with-U-Net/
├── Image_segmentation_Unet_v2.ipynb    # Main implementation notebook
├── outputs.py                          # Model architecture validation
├── test_utils.py                       # Testing utilities
├── images/                             # Visualization assets
│   ├── carseg.png
│   ├── decoder.png
│   ├── encoder.png
│   └── unet.png
└── README.md                           # This file
```

### Dependencies

- TensorFlow 2.x
- NumPy
- Matplotlib
- ImageIO
- Pandas

### Course Context

This assignment was completed as part of the **Deep Learning Specialization** offered by DeepLearning.AI on Coursera. The specialization covers:

- Neural Networks and Deep Learning
- Improving Deep Neural Networks
- **Convolutional Neural Networks** (This assignment)
- Sequence Models
- Structuring Machine Learning Projects

### References

- [U-Net: Convolutional Networks for Biomedical Image Segmentation](https://arxiv.org/abs/1505.04597)
- [Deep Learning Specialization - Coursera](https://www.coursera.org/specializations/deep-learning)
- [TensorFlow Documentation](https://www.tensorflow.org/)

### Assignment Completion

This project successfully demonstrates mastery of:

- Advanced CNN architectures
- Semantic segmentation techniques
- TensorFlow/Keras implementation
- Model evaluation and visualization
- Deep learning best practices

**Grade:** [To be determined by instructor]

---

_This assignment represents my original work completed as part of the Deep Learning Specialization course requirements._
