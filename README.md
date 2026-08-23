# Artificial Neural Network for Regression

An end-to-end Deep Learning project using **PyTorch** to predict electrical energy output from environmental and operational parameters of a power plant.

The project focuses on understanding the complete workflow of building and training an Artificial Neural Network (ANN) for a regression problem — from data preprocessing and feature scaling to model training, validation, checkpointing, and evaluation.

---

## 📌 Project Overview

The objective of this project is to predict **Produced Electrical Energy (PE)** using four input features:

- **AT** — Ambient Temperature
- **V** — Exhaust Vacuum
- **AP** — Ambient Pressure
- **RH** — Relative Humidity

### Problem Type

**Supervised Learning → Regression**

### Target Variable

`PE` — Produced Electrical Energy

---

## 🧠 Model Architecture

The ANN was implemented using PyTorch.

```text
Input Layer
4 Features
    ↓
Linear Layer
4 → 6 neurons
    ↓
ReLU
    ↓
Linear Layer
6 → 6 neurons
    ↓
ReLU
    ↓
Output Layer
6 → 1 neuron

⚙️ Tech Stack
Python
PyTorch
Pandas
NumPy
Scikit-learn
Matplotlib
