# Logistic Regression from Scratch (Python)

## 📌 Project Overview

This project demonstrates the implementation of **Logistic Regression from scratch using Python**, without relying on machine learning libraries such as scikit-learn.  
The goal of this project is to understand the internal working of logistic regression, including the sigmoid function, loss calculation, gradient descent, and prediction.

This repository is mainly created for learning and academic purposes.

---

## 🧠 What is Logistic Regression?

Logistic Regression is a supervised machine learning algorithm used for **binary classification problems**.  
It predicts probabilities between 0 and 1 using the **sigmoid function**, and converts them into class labels (0 or 1).

---

## 🎯 Objectives of the Project

- Implement logistic regression manually using NumPy
- Understand sigmoid activation and cost function
- Apply gradient descent for training
- Predict class labels
- Learn machine learning fundamentals without libraries

---

## 🛠 Technologies Used

- Python  
- NumPy  
- Jupyter Notebook  
- Matplotlib (if used for visualization)

---

## 📂 Project Structure

Logistic-Regression-from-Scratch/
│
├── Logistic_Regression_from_Scratch.ipynb
└── README.md

---

## ⚙️ Methodology

### 1. Initialize Parameters
Weights and bias are initialized to zero.

### 2. Sigmoid Function
Used to convert linear values into probabilities:

σ(z) = 1 / (1 + e^-z)

---

### 3. Cost Function

Binary Cross Entropy Loss is used:

L = -[y log(ŷ) + (1 - y) log(1 - ŷ)]

---

### 4. Gradient Descent

Weights and bias are updated iteratively to minimize the loss:

w = w - α * dw  
b = b - α * db  

Where α is the learning rate.

---

### 5. Prediction

If predicted probability ≥ 0.5 → Class 1  
Else → Class 0

---

## ✅ Results

- Loss decreases during training
- Model learns decision boundary
- Correct class predictions are obtained
- Parameters converge gradually

---

## 📈 Key Learnings

- How logistic regression works internally
- Importance of sigmoid function
- Role of gradient descent
- How loss minimization improves model performance
- Core machine learning concepts

---

## ⚠️ Limitations

- No real-world dataset used
- No evaluation metrics like accuracy or confusion matrix
- Only binary classification supported

---

## 🚀 Future Improvements

- Add real datasets
- Include accuracy and confusion matrix
- Extend to multiclass classification
- Compare with scikit-learn implementation

---

## 🧾 Conclusion

This project successfully implements Logistic Regression from scratch and provides a clear understanding of its working principles.  
It is a beginner-friendly educational project that strengthens core machine learning concepts.

---

## 👩‍💻 Author

Vaishnavi

---

## ⭐ If you like this project, give it a star!
