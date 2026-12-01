# Week 1 – Data Basics, Python, Cleaning, EDA & Visualisation

---

## Day 1 – Introduction to Data

### Data vs Information
- **Data** is a collection of raw facts and figures that have no meaning by themselves.
- **Information** is processed and organised data that has meaning and is useful for decision-making.

**Example:** To maintain weekly information on road accidents, we collect raw data from newspapers, etc. If we then need *monthly* information, the weekly information becomes the *data* for that next level of processing.

> Information at one level can become raw data for the next level.

### Key Terms
| Term | Meaning |
|------|---------|
| **Outliers** | Values that are very different from the other values in a dataset |
| **Structured data** | Data organised in rows and columns, stored in databases or spreadsheets |
| **Unstructured data** | Data with no fixed format or structure (text, images, audio, video) |
| **Primary data** | Data collected directly by the researcher for a specific purpose |
| **Secondary data** | Data already collected by someone else and reused for research |

---

## Day 2 – Python Basics & Pandas

Python is **dynamically typed**: we do not need to declare a variable's type before using it.

```python
age = 29
print(type(age))
# Output: <class 'int'>
```

### Data Structures in Python

| Structure | Properties | Example |
|-----------|-----------|---------|
| **List** | Ordered, mutable | `marks = [10, 20, 30]` |
| **Tuple** | Ordered, immutable | `months = ('jan', 'feb', 'march')` |
| **Dictionary** | Key–value pairs; keys must be unique and immutable (insertion-ordered in Python 3.7+) | `user = {'name': 'Alex', 'age': 20}` |
| **Set** | Unordered, duplicates eliminated, written with `{}` | `ids = {101, 102, 101}` |

Accessing a specific value from a dictionary:
```python
print(user['name'])   # Alex
```

Set output:
```python
ids = {101, 102, 101}
print(ids)            # {101, 102}
```

### Pandas
**pandas** is a library used for data manipulation and analysis.
```python
import pandas as pd
```

---

## Day 3 – Data Cleaning

Steps to handle data:
1. Understand the data
2. Clean the data (remove redundant values, handle missing values)

**Regex** (Regular Expression) is a pattern-matching tool useful for cleaning text.

### Handling Missing Values
```python
df.dropna()          # drops every row that contains a null value
```
Instead of dropping, we can **fill** missing values:
- Fill with **mean / median** → numerical columns
- Fill with **mode** → categorical columns

```python
df['age'] = df['age'].fillna(df['age'].mean())
df['city'] = df['city'].fillna(df['city'].mode()[0])
```

### Handling Duplicate Rows
```python
df.duplicated()                 # True for rows that are duplicates
df = df.drop_duplicates()       # removes them
```

### Standardising Data
The same value written with different spellings/cases is treated as different values, so we standardise it.
```python
df['Gender'] = df['Gender'].str.title()
df['Name']   = df['Name'].str.strip()     # removes extra spaces
```

### Outliers
Outliers are values that lie far outside the normal range (visible in a boxplot). The **IQR method** is the standard mathematical way to detect them:

```
IQR   = Q3 - Q1
Lower = Q1 - 1.5 * IQR
Upper = Q3 + 1.5 * IQR
```
Values outside `[Lower, Upper]` are outliers.

### Save the Cleaned Data
After all updates, save the cleaned dataset (e.g., to Drive) so the work is never lost.
```python
df.to_csv('cleaned_data.csv', index=False)
```

---

## Day 4 – EDA (Exploratory Data Analysis)

After cleaning, we analyse the dataset: how many rows/columns, what values each column contains, etc.

| Code | Purpose |
|------|---------|
| `df.shape` | Number of rows and columns |
| `df['dept'].unique()` | Distinct values in a column |
| `df['dept'].nunique()` | *Count* of distinct values |
| `df['dept'].value_counts()` | How many times each value occurs |

### Types of Analysis
- **Univariate** – a single column (mean, median, mode, min, max)
- **Bivariate** – relationship between two columns
- **Multivariate** – relationship among more than two columns

### Crosstab
`pd.crosstab()` works like a `groupby`, but presents the result as a table (frequency distribution table). It is bivariate: one column against another.

### Correlation
```python
corr = df.corr(numeric_only=True)
```
| Value | Meaning |
|-------|---------|
| `1.0` | Perfect positive correlation |
| `-1.0` | Perfect negative correlation |
| `0.0` | No linear correlation |

### Sorting
```python
df.sort_values(by='CGPA', ascending=False)   # default is ascending=True
```

### Feature Engineering (intro)
Create a new column based on an existing one:
```python
df['excellent'] = df['cgpa'] >= 9
```
This creates a column `excellent` with `True`/`False` values.

---

## Day 5 – Data Visualisation

Visualisation is the graphical representation of data and shows relationships between variables. **Matplotlib** and **Seaborn** are the two main libraries.

| Graph | Data Type | Used For |
|-------|-----------|----------|
| Histogram | Numerical | Distribution |
| Boxplot | Numerical | Outliers and spread |
| Countplot | Categorical | Frequency count |
| Bar Chart | Categorical + Numerical | Comparison |
| Pie Chart | Categorical | Percentage |
| Line Chart | Time series | Trend |
| Scatter Plot | Numerical + Numerical | Relationship |
| Heatmap | Numerical | Correlation |
| Pair Plot | Multiple numerical | Multiple relationships |
| Violin Plot | Numerical + Category | Distribution comparison |
| KDE Plot | Numerical | Probability distribution |
| Area Chart | Time series | Cumulative trend |
