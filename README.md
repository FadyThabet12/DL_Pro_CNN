# MNIST Handwritten Digit Recognition using CNN

# Problem Description
This project implements Convolutional Neural Networks (CNNs) using PyTorch to classify handwritten digits from the MNIST dataset.
Two experiments were conducted by changing:
- Number of layers
- Learning rate
- Batch size

The project also includes:
- Data preprocessing
- Batch Normalization
- Dropout
- Accuracy and Loss visualization
- Results comparison table
---
# Dataset
MNIST Dataset:
https://pytorch.org/vision/main/generated/torchvision.datasets.MNIST.html

Dataset contains:
- 60,000 training images
- 10,000 testing images
- 10 classes (digits 0–9)

---

# Technologies Used

- Python
- PyTorch
- Torchvision
- Matplotlib
- Pandas

---

# Project Structure

```bash
project/
│
├── notebook.ipynb
├── README.md
```

---

# Experiments

## Experiment 1
- Small CNN
- Learning Rate = 0.001
- Batch Size = 32

## Experiment 2
- Deep CNN
- Learning Rate = 0.0005
- Batch Size = 64

---

# Results

| Model | Learning Rate | Batch Size | Accuracy |
|------|------|------|------|
| Small CNN | 0.001 | 32 | 99.21% |
| Deep CNN | 0.0005 | 64 | 99.00% |

---
# Visualizations

The project includes:
- Training Accuracy Curve
- Training Loss Curve

---

# Features Used

- CNN Architecture
- Batch Normalization
- Dropout
- Multiple Experiments
- Results Comparison

---

# Author

Fady Thabet