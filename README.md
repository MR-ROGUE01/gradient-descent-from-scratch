# 🚀 Gradient Descent From Scratch

A hands-on Machine Learning project that demonstrates how different variants of **Gradient Descent** work under the hood by implementing them from scratch using Python and NumPy.

Instead of relying entirely on Scikit-Learn, this repository focuses on understanding the mathematics and optimization process behind Linear Regression training.

---

## 📚 Topics Covered

### 1️⃣ Ordinary Least Squares (OLS)

* Linear Regression using Scikit-Learn
* Understanding slope and intercept
* Visualizing the best-fit line

### 2️⃣ Batch Gradient Descent (BGD)

* Custom implementation from scratch
* Uses the entire dataset for each update
* Understanding cost minimization

### 3️⃣ Stochastic Gradient Descent (SGD)

* Updates parameters using a single random sample
* Faster for large datasets
* Demonstrates noisy but efficient convergence

### 4️⃣ Mini-Batch Gradient Descent (MBGD)

* Combines advantages of BGD and SGD
* Updates using small batches of samples
* Commonly used in modern Machine Learning and Deep Learning

---

## 🛠️ Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Scikit-Learn
* Jupyter Notebook

---

## 📂 Repository Structure

```text
Day_56(part_1).ipynb      → OLS Linear Regression Basics
Day_56(part_2).ipynb      → Model Evaluation & Validation
Day_58.ipynb             → Batch Gradient Descent
Day_59.ipynb             → Stochastic Gradient Descent
Day_60.ipynb             → Mini-Batch Gradient Descent
```

---

## 🎯 Learning Outcomes

By completing these implementations, I learned:

* How Linear Regression minimizes loss
* The role of derivatives and gradients
* How Gradient Descent updates parameters
* Differences between Batch, Stochastic, and Mini-Batch GD
* Why optimization algorithms are fundamental to Machine Learning

---

## 🔍 Gradient Descent Variants Comparison

| Algorithm     | Data Used Per Update | Speed    | Stability |
| ------------- | -------------------- | -------- | --------- |
| Batch GD      | Entire Dataset       | Slow     | High      |
| SGD           | One Sample           | Fast     | Noisy     |
| Mini-Batch GD | Small Batch          | Balanced | Good      |

---

## 📈 Future Improvements

* Momentum Gradient Descent
* Nesterov Accelerated Gradient
* RMSProp
* Adam Optimizer
* Learning Rate Scheduling

---

### ⭐ If you found this repository useful, consider giving it a star.
