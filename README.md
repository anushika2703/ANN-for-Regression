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
```

The network consists of:

2 fully connected hidden layers
ReLU activation functions
1 output neuron for continuous regression prediction

⚙️ Tech Stack
Python
PyTorch
Pandas
NumPy
Scikit-learn
Matplotlib

📊 Results

The best saved model achieved:

Metric	Result
Training MSE	20.57
Testing MSE	18.79
R² Score	0.9343

The model achieved an R² score of approximately 93.43%, indicating that the model explains a large proportion of the variation in the target variable on the test data.

📈 Training Analysis

Training and validation losses were tracked across 100 epochs.

The loss decreased significantly during the initial training stages and later stabilized around the lower loss region.

This helped visualize how the model learned over time and provided a practical understanding of the relationship between training and validation performance.

🚀 How to Run
1. Clone the repository
```
git clone <YOUR-GITHUB-REPOSITORY-URL>
cd ANN-for-Regression
```
2. Install dependencies
```
pip install -r requirements.txt
```
3. Open the notebook
```
jupyter notebook ANN_forRegression.ipynb
```
Run the notebook cells sequentially.

🔍 Future Improvements

Some possible improvements to explore:

Hyperparameter tuning
Experimenting with different ANN architectures
Comparing ANN performance with traditional regression algorithms
Testing different optimizers and learning rates
Adding additional evaluation visualizations
Implementing early stopping
Building a simple interface for making predictions

👩‍💻 Author

Anushika Payasi
Computer Science Engineering | Computational & Data Science
Interested in Machine Learning, Deep Learning, AI and Data Science.

⭐ If you found this project useful, feel free to explore the repository and connect with me!
