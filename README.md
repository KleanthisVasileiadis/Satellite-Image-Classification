# Introduction

Satellite imagery provides useful information about the Earth's surface and has become an important resource on many applications such as environmental monitoring, urban planning, agricultural management and land-use analysis. With the increasing availability of satelite data, remote sensing tasks and especially land-use analysis has become an important task in computer vision. However, manually analyzing hundreds or even thousand of satellite images is time consuming, making an automated image classification approach very useful.

# Dataset

In this project we focus on satellite image classification using the EuroSAT dataset, a publicly available dataset designed for satellite image classification based on Sentinel-2 imagery. The dataset consists of 27.000 images that are distributed across 10 different classes, including annual crops, forest, herbaceous vegetation, highway, industrial buildings, residential areas, rivers and other geographical categories. Each image’s dimensions are by default 64 X 64. Since Sentinel-2 contains 13 spectral bands in total, the classification task can be done with many different band combinations with the most common one being RGB(channels 2, 3 and 4). However, we decided that every channel has its own importance and so the classification task is implemented across all 12 channels. The dataset is fairly balanced with the range of images in each class being from 2000 to around 3500 and is already pre-split to train, validation and test sets as shown in figures 1 and 2.

# Baselines

To establish initial performance, three different classification models were implemented: a Support Vector Machine(SVM) with hinge loss and L2 regularization, a Multilayer Perceptron(MLP) with two hidden layers and RELU activations, a Convolutional Neural Network(CNN) with three convolution layers with RELU activations and max-pooling and a Residual Network(ResNet) through skip connections and residual blocks. These models allow us to compare classical machine learning approaches with neural networks and investigate how different architectures perform on multispectral satellite imagery. The accuracy of each model on validation and test set is the following:

**Table: Validation and test accuracy of the baseline models.**

| Model | Validation Accuracy (%) | Test Accuracy (%) |
|:------|------------------------:|------------------:|
| SVM   | 71.5%                   | 72.2%             |
| MLP   | 76%                     | 79.6%             |
| CNN   | 96%                     | 96.6%             |
| ResNet | 97.3%                  | 97.5%             |

## Core Models

- **SVM** `Baselines/SVM.ipynb`: Support Vector Machine for classification using optimal decision boundaries.
- **MLP** `Baselines/MLP.ipynb`: Fully connected feedforward neural network.
- **CNN** `Baselines/CNN.ipynb`: Convolutional neural network for spatial feature extraction.
- **ResNet** `Baselines/ResNet.ipynb`: Residual Network 

# Future work

Moving forward, we will try to improve the scores even more through an attention based architecture like a Swin Transformer.
