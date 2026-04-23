# Topic 9: Introduction to Modelling Libraries in Python

## Learning Outcomes

Setelah menyelesaikan topik ini, kamu akan mampu:
- Menggunakan **scikit-learn** untuk machine learning
- Menerapkan **cross-validation** untuk model evaluation
- Membangun model **Regression** (Linear, Multiple Linear)
- Membangun model **Classification** (Decision Tree)
- Mengevaluasi model dengan metrics yang tepat

---

## Outline

1. [Introduction to scikit-learn](#introduction-to-scikit-learn)
2. [Regression](#regression)
3. [Classification](#classification)

---

## Introduction to scikit-learn

### Basic Workflow

```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score

# 1. Prepare data
X = df[['feature1', 'feature2']]
y = df['target']

# 2. Split data
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42
)

# 3. Create model
model = LogisticRegression()

# 4. Train model
model.fit(X_train, y_train)

# 5. Predict
y_pred = model.predict(X_test)

# 6. Evaluate
accuracy = accuracy_score(y_test, y_pred)
```

### Cross-Validation

```python
from sklearn.model_selection import cross_val_score

# K-fold cross-validation
scores = cross_val_score(model, X_train, y_train, cv=5)
print(f"CV Scores: {scores}")
print(f"Mean CV Score: {scores.mean():.4f}")
```

---

## Regression

### Linear Regression

```python
from sklearn.linear_model import LinearRegression
from sklearn.metrics import r2_score, mean_squared_error

# Create model
model = LinearRegression()

# Train
model.fit(X_train, y_train)

# Predict
y_pred = model.predict(X_test)

# Evaluate
r2 = r2_score(y_test, y_pred)
mse = mean_squared_error(y_test, y_pred)
rmse = np.sqrt(mse)

# Coefficients
print(f"Intercept: {model.intercept_}")
print(f"Coefficients: {model.coef_}")
```

### Multiple Linear Regression

Multiple Linear Regression (MLR) menggunakan multiple features untuk memprediksi target variable.

```python
# MLR automatically handles multiple features
X = df[['feature1', 'feature2', 'feature3']]
y = df['target']

model = LinearRegression()
model.fit(X_train, y_train)
```

---

## Classification

### Decision Tree Classification

```python
from sklearn.tree import DecisionTreeClassifier
from sklearn.metrics import (
    accuracy_score, precision_score, 
    recall_score, f1_score
)

# Create model
model = DecisionTreeClassifier(max_depth=5, random_state=42)

# Train
model.fit(X_train, y_train)

# Predict
y_pred = model.predict(X_test)

# Evaluate
print(f"Accuracy: {accuracy_score(y_test, y_pred):.4f}")
print(f"Precision: {precision_score(y_test, y_pred):.4f}")
print(f"Recall: {recall_score(y_test, y_pred):.4f}")
print(f"F1-Score: {f1_score(y_test, y_pred):.4f}")
```

### Decision Tree Parameters

- `max_depth`: Maximum depth of the tree
- `min_samples_split`: Minimum samples required to split
- `min_samples_leaf`: Minimum samples required at leaf node
- `criterion`: 'gini' or 'entropy'

---

## File Praktikum

| File | Deskripsi |
|------|-----------|
| [notebook-09-practice.ipynb](notebook-09-practice.ipynb) | Hands-on terbimbing untuk semua konsep |
| [exercise-09.ipynb](exercise-09.ipynb) | Latihan mandiri dengan instruksi |
| [seeknal-connection.md](seeknal-connection.md) | Hubungan konsep dengan Seeknal platform |

---

## Practice Challenge

> **Case**: Predictive analysis dapat dilakukan dengan membuat classification atau regression model. Setiap analisis memiliki success parameters yang disebut metrics.
>
> **Task**: Sebutkan metrics untuk masing-masing predictive analysis (regression dan classification)!

---

## References

1. Navlani, Avinash, et al. *Python Data Analysis* (3rd ed.). Ch. 9, 10.
2. McKinney, Wes. *Python for Data Analysis* (3rd ed.). Ch. 6.
3. [scikit-learn Documentation](https://scikit-learn.org/stable/)
