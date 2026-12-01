# Week 4 – Regression, Feature Selection & Hyperparameters

---

## Day 15 – Regression

Regression means **predicting a continuous value**.

| Algorithm | Behaviour |
|-----------|-----------|
| **Linear Regression** | Considers all features |
| **Lasso (L1)** | Selects important features by shrinking unimportant coefficients to zero; very aggressive |
| **Ridge (L2)** | Shrinks the range/size of all coefficients but keeps all features |

### Alpha (regularisation strength)
| Alpha | Strength |
|-------|----------|
| `0.1` | Low |
| `1.0` | Average |
| `100` | Very aggressive |

---

## Day 16 – Feature Selection

We **select important features** and remove the unimportant ones.

### 1. Filter Method
```
All features → select subset → learning algorithm → performance
```
Techniques:
- **Variance Thresholding** – features with low variance are removed
- **Correlation Coefficient**
- **Chi-squared Test** – checks the relationship between a (non-negative) feature and the target; it can never take negative values

### 2. Wrapper Method
The subset selection and learning algorithm are **combined**: the model is trained on subsets and performance decides the best one.

### 3. Embedded Method
Feature selection happens **during** model training (e.g., Lasso).

---

## Day 17 – Wrapper Methods

1. **Forward Selection** – start with no features and add one at a time (increment)
2. **Backward Selection** – start with all features and remove one at a time (decrement)
3. **Recursive Feature Elimination (RFE)** – repeatedly train, remove the weakest feature, repeat

```python
from sklearn.feature_selection import RFE
from sklearn.linear_model import LinearRegression
rfe = RFE(LinearRegression(), n_features_to_select=5)
```

---

## Day 18 – Hyperparameters

**Hyperparameters** are parameters that are **set before training** (not learned from data).

Example: `random_state = 42`, `max_depth`, `alpha`, `n_neighbors`
