# Decision-Tree
# 🌳 Classification with Decision Trees

This repository demonstrates the implementation of **Decision Trees**, a versatile Supervised Learning algorithm used for classification. The project explores how the model makes "decisions" by splitting data into branches to reach a final categorical prediction.

---

## 🛠️ The Machine Learning Stack
* **Python**: Core logic.
* **Pandas**: For data manipulation and feature selection.
* **Scikit-Learn**: For the `DecisionTreeClassifier` and performance evaluation.
* **Matplotlib**: To visualize the actual structure of the tree.

---

## 🧠 Key Concepts Implemented

### 1. The Tree Structure
The model builds a hierarchy consisting of:
* **Root Node:** The top-level split based on the most important feature.
* **Decision Nodes:** Internal nodes where the data is split further.
* **Leaf Nodes:** The final "buckets" representing the predicted class.

### 2. Splitting Criteria (Entropy & Gini)
The model calculates how to split the data by measuring "purity":
* **Gini Impurity:** Measures how often a randomly chosen element would be incorrectly labeled.
* **Entropy:** Measures the "disorder" or randomness in the data. The goal is to maximize **Information Gain**.

### 3. Model Training & Testing
* Trained the `DecisionTreeClassifier` on a labeled dataset.
* Evaluated accuracy by comparing predicted labels against the test set.
* Visualized the tree to see the logic behind every single prediction.

---

## 📊 Why use Decision Trees?
Decision Trees are widely used in business and medicine because:
* **Interpretability:** You can literally "read" the model's logic.
* **No Scaling Required:** Unlike Regression, Decision Trees don't require feature scaling (normalization).
* **Handles Non-Linearity:** They can capture complex relationships that straight lines cannot.



---

## 🚀 How to Run

1. **Clone the repo:**
   ```bash
   git clone [https://github.com/Manaswi9123/Python-DataScience-Fundamentals.git](https://github.com/Manaswi9123/Python-DataScience-Fundamentals.git)
