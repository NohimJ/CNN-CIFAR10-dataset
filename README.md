# CIFAR-10 Image Classification with PyTorch CNN

## Overview

This project is mean to develop my understanding on neural networks, It follows a tutorial from this link [Image Classifican CNN in Pytorch](https://www.youtube.com/watch?v=CtzfbUwrYGI). It implements a **Convolutional Neural Network (CNN)** using **PyTorch** to classify images from the **CIFAR-10 dataset**.

CIFAR-10 contains **60,000 32×32 color images** in 10 classes:



The network is trained to recognize these classes and achieves **~86% test accuracy** after 30 epochs.

---

## Project Structure

- **Data preprocessing:**  
  Images are converted to PyTorch tensors and normalized to `[-1, 1]`.

- **CNN Architecture:**  
  - `conv1`: 3 input channels → 12 feature maps, 5×5 kernel  
  - Max Pooling 2×2  
  - `conv2`: 12 → 24 feature maps, 5×5 kernel  
  - Max Pooling 2×2  
  - Fully connected layers: `fc1 → fc2 → fc3` producing 10-class output  

- **Training:**  
  - Loss function: `CrossEntropyLoss`  
  - Optimizer: `Stochastic Gradient descent` with learning rate `0.001` and momentum `0.9`  
  - 30 epochs  

- **Model saving/loading:**  
  - Saved as `trained_net.pth`  
  - Reloadable for evaluation  

- **Evaluation:**  
  - Accuracy computed on test dataset  
  - Achieved **~85.8% accuracy**

---
