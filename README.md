# part-2-cnn-computer-vision
# CNN Computer Vision - Manufacturing Defect Classification

## Problem Identification

This dataset represents an Image Classification problem.

The goal is to classify product images into one of four categories:

- normal
- scratch
- dent
- stain

Image classification is appropriate because each image belongs to exactly one class.

---

# Dataset Exploration

The dataset contains four image classes:

- normal
- scratch
- dent
- stain

The exploration process included:

- Counting images per class
- Displaying sample images
- Checking image dimensions
- Identifying dataset imbalance

---

# Image Preprocessing

The preprocessing steps included:

- Resizing images to 128x128
- Normalizing pixel values
- Splitting into train and test sets
- Data augmentation

---

# CNN Model Creation

The CNN architecture includes:

- Convolution layers
- ReLU activation
- MaxPooling layers
- Flatten layer
- Dense layers
- Softmax output layer

Optimizer:
- Adam

Loss Function:
- Sparse Categorical Crossentropy

---

# Model Training and Evaluation

The CNN model was evaluated using:

- Training accuracy/loss
- Validation accuracy/loss
- Confusion matrix
- Sample predictions

---

# CNN Concepts

## What is Convolution?

Convolution is the process of applying filters to images to detect important patterns such as edges, textures, and shapes.

## Why is Pooling Used?

Pooling reduces image dimensions and helps reduce computation while preserving important features.

## Why is ReLU Commonly Used?

ReLU helps introduce non-linearity and speeds up training.

## Why are CNNs Better for Image Data?

CNNs automatically learn image features and spatial relationships, making them highly effective for computer vision tasks.

---

# Business Use Case Mapping

This computer vision solution can be used in manufacturing quality inspection.

Factories can automatically detect defects such as scratches, dents, and stains on products before shipment. This improves quality control, reduces manual inspection effort, and minimizes defective products reaching customers.
