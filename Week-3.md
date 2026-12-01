# Week 3 – Supervised Learning, Classification & Decision Trees

---

## Day 11 – Supervised Learning

In **supervised learning** we give the model **labelled data** (both input and output), and it learns to predict the result.

### Two Types
**1. Classification** – predicts a category / exact class.
- Example: placement status (placed / not placed)
- Algorithm: **Logistic Regression**

**2. Regression** – predicts / estimates a continuous number.
- Example: salary
- Algorithms: **Linear, Ridge, Lasso**

---

## Day 12 – Classification Algorithms

- Naive Bayes
- KNN (K-Nearest Neighbours)
- SVM (Support Vector Machine)
- Decision Tree
- … and more

---

## Day 13 – Project Discussion & Checking

Points to check for any dataset:
- Check for **correlation**: one column may be related to another.
- Check and **remove outliers**.
- Handling **duplicate, null and missing values** is compulsory in every dataset.

---

## Day 14 – Decision Tree

- **Entropy** – measure of impurity/disorder in the data.
- **Gini Index** – another measure of impurity; lower Gini means a purer split.

### Overfitting
A model that gets (near) **100% accuracy on training data** but performs poorly on new data is **overfit**. If accuracy looks like 100%, we should suspect overfitting and tune the depth or other parameters.

```python
from sklearn.tree import DecisionTreeClassifier
model = DecisionTreeClassifier(criterion='gini', max_depth=5, random_state=42)
```
