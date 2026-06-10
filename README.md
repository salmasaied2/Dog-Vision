# 🐶 End-to-End Multi-Class Dog Breed Classification

This repository contains an end-to-end Deep Learning project that builds a multi-class image classifier using **TensorFlow 2.x** and **TensorFlow Hub**. The goal of the project is to identify the breed of a dog given an image.

---

## 📌 Project Overview

Imagine taking a photo of a dog at a café and wanting to instantly know its breed. This notebook solves that problem by training a convolutional neural network (CNN) on unstructured image data to recognize **120 different breeds of dogs**.

### 1. Problem Definition
Identify the breed of a dog based on an input image (Multi-class image classification).

### 2. Data
The dataset used in this project comes from Kaggle's **Dog Breed Identification Competition**. 
* It consists of a training set and a test set of images of dogs.
* There are **120 distinct classes** (dog breeds) to predict.
* Dataset link: [Kaggle Dog Breed Identification](https://www.kaggle.com/c/dog-breed-identification/data)

### 3. Evaluation
The evaluation metric for this project is **Multi-Class Log Loss** between the predicted probability and the observed target.

### 4. Features
* **Data Type:** Unstructured data (Images).
* **Approach:** Deep Learning / Transfer Learning (utilizing pre-trained models from TensorFlow Hub to maximize accuracy with efficient training time).

---

## 🛠️ Tech Stack & Tools

* **Language:** Python 3
* **Framework:** TensorFlow 2.x
* **Model Source:** TensorFlow Hub (Pre-trained Deep Learning models)
* **Environment:** Google Colab (GPU accelerated)
* **Libraries:** NumPy, Pandas, Matplotlib, Scikit-Learn

---

## 🚀 Workflow Pipeline

1. **Data Exploration & Preprocessing:** * Loading image paths and labels.
   * Transforming images into Tensors.
   * Resizing images and normalizing pixel values.
   * Splitting data into training and validation sets.
   * Creating data batches (`tf.data` pipeline) for optimal GPU utilization.
2. **Modeling:** * Building a Transfer Learning model using a pre-trained feature extractor from TensorFlow Hub (e.g., MobileNetV2 or EfficientNet).
   * Defining the neural network architecture (Input, Layer, Output shape matching 120 classes).
3. **Training & Callbacks:** * Training the model on the Kaggle dataset.
   * Implementing early stopping to prevent overfitting and TensorBoard for logging.
4. **Evaluation & Predictions:** * Evaluating model performance using visual predictions and validation loss.
   * Making predictions on custom/test dog images.
