# ML_ASSIGNMENT_3

## Overview
This project presents a systematic study of supervised and unsupervised machine learning techniques using the CIFAR-10 dataset. It investigates neural network architecture design, regularization, spatial inductive bias, autoencoders, kernel SVMs, and clustering.

The experiments demonstrate how model architecture and inductive bias affect performance, generalization, robustness, and learned representations.

## Experiments

### Q1 – MLP Architecture and Memorization
- Comparison of plain MLP, regularized MLP, and Patch-MLP.
- Study of weight decay and spatial grouping of pixels.
- Investigation of memorization under random label noise.
- Analysis of training, validation, and test accuracy.

### Q2 – CNN vs. MLP
- Comparison of CNN and MLP under similar parameter budgets.
- Investigation of spatial inductive bias.
- Experiments with pixel permutation and block-shuffling.
- Evaluation of model calibration using Expected Calibration Error (ECE).

### Q3 – Autoencoders
- Comparison of autoencoder bottleneck sizes: 16, 128, and 1024.
- Evaluation of autoencoder and denoising autoencoder.
- Reconstruction error analysis.
- Evaluation of latent representations using linear probing and k-NN.

### Q4 – Kernel SVM and Clustering
- Comparison of Linear, Polynomial, and RBF kernels.
- Hyperparameter evaluation using different values of C.
- Analysis of decision boundaries between confused class pairs.
- Comparison of SVM predictions with K-Means clustering.

## Dataset
**CIFAR-10**

CIFAR-10 consists of 10 image classes and is used for image classification experiments involving neural networks, feature representations, kernel methods, and unsupervised clustering.

## Technologies Used
- Python
- Machine Learning
- Neural Networks
- Multi-Layer Perceptron (MLP)
- Convolutional Neural Network (CNN)
- Autoencoders
- Denoising Autoencoders
- Support Vector Machines (SVM)
- K-Means Clustering
- k-Nearest Neighbors (k-NN)

## Key Results
- Best fully connected model (Patch-MLP): **62.1% test accuracy**
- CNN test accuracy: **86.5%**
- RBF SVM test accuracy: **48.9%**
- Autoencoder with bottleneck size 1024: **Test MSE ≈ 2.907 × 10⁻³**
- Denoising autoencoder latent representation: **51.4% linear probe accuracy**
