# Potato Leaf Disease Classification using Deep Transfer Learning

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.15+-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-Transfer%20Learning-D00000?style=flat&logo=keras&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

## Abstract
This project presents an automated computer vision system designed to classify potato leaf diseases. Early identification of plant diseases such as Early Blight and Late Blight is critical for food security and agricultural yield optimization. By leveraging Transfer Learning with the VGG16 convolutional neural network architecture, this solution achieves high classification accuracy with a computationally efficient pipeline suitable for deployment in resource-constrained environments.

---

## Dataset Description
The model is trained on the PlantVillage dataset, specifically the potato leaf subset. The dataset is structured into three distinct classes:

1.  **Potato___Early_blight**: Characterized by concentric rings and brown spots.
2.  **Potato___Late_blight**: Characterized by dark, water-soaked lesions.
3.  **Potato___healthy**: Foliage showing no signs of disease.

**Data Preprocessing:**
* **Image Resizing:** 180 x 180 pixels.
* **Normalization:** Pixel values scaled to the range [0, 1].
* **Augmentation:** Applied to the training set to mitigate overfitting (Rotation: 30 degrees, Shear, Zoom, Width/Height Shift).

---

## Methodology & Architecture

The solution utilizes VGG16, a deep convolutional network pre-trained on the ImageNet database, as the feature extractor.

### Model Configuration:
* **Base Model:** VGG16 (weights='imagenet', include_top=False).
* **Feature Extraction:** All base layers are frozen to preserve learned spatial hierarchies.
* **Classification Head:**
    * Flatten Layer.
    * Dense Layer: 256 units, ReLU activation.
    * Dropout: Rate of 0.5 (to ensure regularization).
    * Output Layer: 3 units, Softmax activation.

**Hyperparameters:**
* **Optimizer:** Adam
* **Learning Rate:** 0.0001
* **Loss Function:** Sparse Categorical Crossentropy
* **Batch Size:** 32
* **Epochs:** 15

---

## Experimental Results

The model was trained for 15 epochs. The training dynamics indicate robust convergence and strong generalization capabilities on the validation set.

### Quantitative Metrics (Final Epoch)
| Metric | Value |
| :--- | :--- |
| **Training Accuracy** | **91.12%** |
| **Validation Accuracy** | **93.99%** |
| **Training Loss** | 0.2558 |
| **Validation Loss** | 0.1492 |

### Performance Analysis
The model achieved a validation accuracy of approximately 94%, slightly outperforming training accuracy. This phenomenon is attributed to the heavy data augmentation applied to the training set, making the training task harder than validation, ensuring the model learns robust features rather than memorizing noise.

---
### Kaggle Dataset Link
Plant Disease :- https://www.kaggle.com/datasets/emmarex/plantdisease
---

## Installation & Setup

### Prerequisites
* Python 3.8+
* Google Colab (recommended for GPU acceleration)
* Google Drive (for dataset hosting)

### Dependencies
Install the required libraries using pip:
```bash
pip install tensorflow opencv-python matplotlib numpy


 
