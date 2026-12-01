# Week 2 – Feature Engineering, PCA, Imbalanced Data & Auto-EDA

---

## Day 6 – Feature Engineering

**Feature engineering** is transforming raw data into useful features that help machine learning models make better predictions. It improves models and makes data easier to understand.

### Techniques
| Technique | Description |
|-----------|-------------|
| **Create** | Make a new column from an existing one |
| **Transform** | Data exists but is in the wrong form (square root, cube root, reciprocal, normalisation) |
| **Encode** | Convert categorical (text) data into numbers so models can process it |
| **Scale** | Bring numerical values to a common range |
| **Bin** | Group continuous values into categories/intervals |
| **Extract** | Pull useful information (numbers, dates) out of an existing feature |
| **Combine** | Merge two or more features into a new, more informative one |

### My Project (Netflix-style dataset)
I used **Create**, **Encode** and **Extract**.
- Extracted/created `age` and `category`.
- Columns now: `title, type, genre, release_year, rating, duration, country, duration_num, age, category`

> **Remember:** after using `LabelEncoder`, the column becomes numeric (int).

```python
from sklearn.preprocessing import LabelEncoder
le = LabelEncoder()
df['type'] = le.fit_transform(df['type'])
```

---

## Day 7 – PCA (Principal Component Analysis)

PCA is used for **dimensionality reduction**: we keep only the important features and reduce the rest.

### Why reduce features?
- More computation
- More memory
- Slower training
- Sometimes lower accuracy

> PCA works only on **numerical** data.

### Decisions in my project
- Removed `release_year` because `age` gives the same information.
- Removed `category` because it gives the same information as `duration_num`.

---

## Day 8 – Imbalanced Classes

A dataset is **imbalanced** when one category in a categorical column has far more records than the others.

**Example:** The target column the model predicts is `type` (Movie / TV Show), label-encoded to 0 and 1. If one class has 1400 records and the other only 200, the data is imbalanced.

### Balancing Techniques
1. Random Over-Sampling
2. Random Under-Sampling
3. SMOTE
4. Tomek Links
5. ADASYN
6. SMOTE + Tomek

---

## Day 9 – Anomaly Detection & Pattern Identification

Methods covered:
- Pattern identification
- Group comparison
- Z-score method
- Pivot table
- Clustering

```python
# Z-score: values with |z| > 3 are usually treated as anomalies
z = (df['col'] - df['col'].mean()) / df['col'].std()
anomalies = df[abs(z) > 3]
```

---

## Day 10 – Auto-EDA Tools

With a single line of code these tools analyse the dataset automatically, so we don't have to manually check for nulls, duplicates, etc.

| Tool | Notes |
|------|-------|
| **ydata-profiling** | Generates a single HTML report with all the details of the dataset; mostly static and less interactive |
| **Sweetviz** | Mainly used to **compare two datasets** (e.g., train vs test) |
| **D-Tale** | Built with a React front end; interactive; best used locally (not in the cloud) |

```python
from ydata_profiling import ProfileReport
ProfileReport(df).to_file('report.html')
```
