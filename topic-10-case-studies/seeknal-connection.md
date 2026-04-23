# Topic 10: Koneksi dengan Seeknal - Case Studies

## Overview

Di topik ini kamu mengerjakan 2 case study end-to-end:
1. **Boston Housing** — Regression untuk memprediksi harga rumah
2. **Employee Attrition** — EDA dan classification untuk memprediksi attrition

Case studies ini menggabungkan semua skill dari Topic 6-9: wrangling, visualization, aggregation, dan modelling.

---

## Case Study 1: Boston Housing — Seeknal Pipeline

### Problem
Prediksi harga rumah (MEDV) berdasarkan 13 features.

### pandas Approach (yang sudah kamu pelajari):
```python
# Load, explore, visualize, train regression model
boston = pd.DataFrame(boston_dataset.data, columns=boston_dataset.feature_names)
boston['MEDV'] = boston_dataset.target

# EDA, correlation, scatter plots
# Train LinearRegression
# Evaluate with RMSE, R2
```

### Seeknal Production Pipeline:

```yaml
# sources/boston_housing.yml
source:
  name: boston_housing
  type: csv
  path: data/boston_housing.csv
  schema:
    - name: RM
      type: float
    - name: LSTAT
      type: float
    - name: MEDV
      type: float
```

```python
# transforms/boston_features.py
from seeknal import transform
import pandas as pd
import numpy as np

@transform
def boston_features(raw_data):
    """Engineer features for housing price prediction"""
    df = raw_data.copy()
    
    # Feature interactions
    df['RM_LSTAT_interaction'] = df['RM'] * df['LSTAT']
    df['RM_squared'] = df['RM'] ** 2
    
    # Handle outliers (cap at 50)
    df['MEDV_capped'] = df['MEDV'].clip(upper=50)
    
    return df

@transform
def train_test_split(features):
    """Split data for training"""
    from sklearn.model_selection import train_test_split
    
    X = features[['RM', 'LSTAT', 'RM_LSTAT_interaction', 'RM_squared']]
    y = features['MEDV_capped']
    
    return train_test_split(X, y, test_size=0.2, random_state=42)

@transform
def train_model(train_data):
    """Train linear regression model"""
    from sklearn.linear_model import LinearRegression
    from sklearn.metrics import r2_score, mean_squared_error
    
    X_train, X_test, y_train, y_test = train_data
    
    model = LinearRegression()
    model.fit(X_train, y_train)
    
    y_pred = model.predict(X_test)
    
    metrics = {
        'r2_score': r2_score(y_test, y_pred),
        'rmse': np.sqrt(mean_squared_error(y_test, y_pred))
    }
    
    # Save model artifact
    return pd.DataFrame([metrics])
```

```yaml
# pipelines/boston_housing.yml
pipeline:
  name: boston_housing_prediction
  schedule: daily
  nodes:
    - name: load_housing_data
      type: source
      config: sources/boston_housing.yml
    
    - name: engineer_features
      type: transform
      depends_on: [load_housing_data]
      config: transforms/boston_features.py
    
    - name: housing_features
      type: feature_group
      depends_on: [engineer_features]
      config: feature_groups/housing.yml
    
    - name: train_model
      type: transform
      depends_on: [housing_features]
      config: transforms/train_model.py
  
  outputs:
    - name: housing_predictions
      type: table
      target: postgresql
```

---

## Case Study 2: Employee Attrition — Seeknal Pipeline

### Problem
Prediksi employee attrition berdasarkan 34 features.

### pandas Approach (yang sudah kamu pelajari):
```python
# Load employee.csv
# EDA: info(), describe(), isnull().sum()
# Visualization: bar plots, box plots, cat plots
# Classification model (Decision Tree)
```

### Seeknal Production Pipeline:

```yaml
# sources/employee_attrition.yml
source:
  name: employee_attrition
  type: csv
  path: data/employee.csv
```

```python
# transforms/employee_features.py
from seeknal import transform
import pandas as pd

@transform
def employee_features(raw_data):
    """Clean and engineer employee features"""
    df = raw_data.copy()
    
    # Drop identifier
    df = df.drop(columns=['EmployeeNumber'], errors='ignore')
    
    # Encode categorical variables
    categorical_cols = ['Department', 'JobRole', 'EducationField', 'Gender']
    df = pd.get_dummies(df, columns=categorical_cols, drop_first=True)
    
    # Create derived features
    df['YearsPerCompany'] = df['TotalWorkingYears'] / (df['NumCompaniesWorked'] + 1)
    df['IncomePerYear'] = df['MonthlyIncome'] * 12 / (df['YearsAtCompany'] + 1)
    
    return df

@transform
def attrition_model(features):
    """Train decision tree classifier"""
    from sklearn.tree import DecisionTreeClassifier
    from sklearn.model_selection import train_test_split
    from sklearn.metrics import accuracy_score, precision_score, recall_score, f1_score
    
    X = features.drop('Attrition', axis=1)
    y = features['Attrition'].map({'Yes': 1, 'No': 0})
    
    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=0.3, random_state=42, stratify=y
    )
    
    model = DecisionTreeClassifier(max_depth=5, random_state=42)
    model.fit(X_train, y_train)
    
    y_pred = model.predict(X_test)
    
    metrics = {
        'accuracy': accuracy_score(y_test, y_pred),
        'precision': precision_score(y_test, y_pred),
        'recall': recall_score(y_test, y_pred),
        'f1_score': f1_score(y_test, y_pred)
    }
    
    return pd.DataFrame([metrics])
```

---

## Semantic Layer untuk Business Metrics

Setelah model jalan, bisnis perlu melihat metrics:

```yaml
# semantic_models/attrition_metrics.yml
semantic_model:
  name: attrition_metrics
  description: Employee attrition analysis metrics
  
  metrics:
    - name: attrition_rate
      type: avg
      column: attrition_flag
      
    - name: avg_income_retained
      type: avg
      column: monthly_income
      filter: "Attrition = 'No'"
      
    - name: avg_income_left
      type: avg
      column: monthly_income
      filter: "Attrition = 'Yes'"
```

```yaml
# exposures/hr_dashboard.yml
exposure:
  name: hr_attrition_dashboard
  type: dashboard
  description: HR attrition analysis dashboard
  depends_on:
    - ref('attrition_metrics')
    - ref('attrition_predictions')
```

---

## Production Context

| Case Study Step | pandas (Analysis) | Seeknal (Production) |
|----------------|-------------------|---------------------|
| Data loading | `pd.read_csv()` | Source definition (YAML) |
| Data cleaning | Manual operations | Transform pipeline nodes |
| EDA/Visualization | matplotlib, seaborn | Profile + artifact generation |
| Feature engineering | Manual pandas | Feature Group (reusable) |
| Model training | scikit-learn | Python transform node |
| Evaluation | Manual metrics | Pipeline output + metadata |
| Reporting | Static plots | Semantic model + BI exposure |
| Scheduling | Manual run | Cron-scheduled pipeline |

---

## Hands-on di Seeknal

1. **Clone repo:**
   ```bash
   git clone https://github.com/rebekz/seeknal-getting-started.git
   cd seeknal-getting-started
   ```

2. **Setup environment:**
   ```bash
   pip install seeknal
   seeknal init
   ```

3. **Challenge — Boston Housing:**
   - Buat source definition untuk Boston Housing dataset
   - Implementasikan feature engineering sebagai transform
   - Definisikan feature group untuk model training
   - Buat Python transform untuk training dan evaluation
   - Generate exposure untuk model metrics

4. **Challenge — Employee Attrition:**
   - Buat pipeline end-to-end dari raw data sampai model evaluation
   - Implementasikan data quality rules (cek missing values, outliers)
   - Buat semantic model untuk HR metrics
   - Schedule pipeline untuk berjalan harian

---

## Key Takeaway

> **Case Studies = Integration of All Skills**
>
> Case studies di Topic 10 menggabungkan:
> - **Wrangling** (Topic 6) → Feature engineering
> - **Visualization** (Topic 7) → EDA dan monitoring
> - **Aggregation** (Topic 8) → Feature computation
> - **Modelling** (Topic 9) → Prediction pipeline
>
> Di production dengan Seeknal, case study ini menjadi **reproducible pipeline** yang:
> - Dijalankan secara otomatis
> - Dilacak versi dan metrics-nya
> - Bisa di-deploy ke production
> - Menyediakan real-time predictions
>
> Seeknal mengubah **one-off analysis** menjadi **production-ready ML system**.
