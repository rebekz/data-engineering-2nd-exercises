# Topic 9: Koneksi dengan Seeknal - Modelling Libraries

## Overview

Di topik ini kamu belajar **Machine Learning** dengan scikit-learn:
- **Cross-validation** — K-fold, grid search, parameter tuning
- **Regression** — Linear regression, multiple linear regression
- **Classification** — Decision tree, evaluation metrics

Di production Data Engineering / MLOps, model training adalah **salah satu output** dari pipeline — yang juga meliputi feature engineering, data validation, dan model serving.

---

## Seeknal Equivalent

### 1. Train-Test Split & Cross-Validation

**scikit-learn:**
```python
from sklearn.model_selection import train_test_split, cross_val_score

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25, random_state=42)
scores = cross_val_score(model, X_train, y_train, cv=5)
```

**Seeknal:**
Seeknal adalah **feature store & pipeline platform**, bukan model training framework. Tapi Seeknal menyediakan:

#### a) Point-in-Time Correctness
```python
from seeknal import feature_group

@feature_group(point_in_time='prediction_date')
def customer_features(transactions):
    return transactions.groupby('customer_id').agg({
        'amount': ['sum', 'mean'],
        'transaction_date': 'max'
    })
```

Point-in-time join memastikan tidak ada **data leakage** — feature di-compute hanya menggunakan data yang tersedia sebelum prediction timestamp. Ini lebih robust daripada manual train_test_split!

#### b) Feature Store for ML
- **Offline store**: Batch feature computation untuk training (Iceberg/PostgreSQL)
- **Online store**: Real-time feature serving untuk prediction

**Referensi:**
- [seeknal-getting-started: Modul 6 - Feature Engineering for ML](https://github.com/rebekz/seeknal-getting-started/tree/main/docs/tutorial)

---

### 2. Feature Engineering Pipeline

**scikit-learn (manual):**
```python
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LinearRegression

X = df[['feature1', 'feature2']]
y = df['target']

scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

model = LinearRegression()
model.fit(X_scaled, y)
```

**Seeknal (Feature Group + Transformation):**
```python
from seeknal import feature_group, transform

@transform
def feature_engineering(raw_data):
    """Clean and engineer features"""
    df = raw_data.copy()
    df['feature1_log'] = np.log1p(df['feature1'])
    df['feature2_ratio'] = df['feature2'] / df['feature1']
    return df

@feature_group
def ml_features(engineered_data):
    """Aggregate features for ML"""
    return engineered_data.groupby('entity_id').agg({
        'feature1_log': ['mean', 'std'],
        'feature2_ratio': 'last'
    }).reset_index()
```

---

### 3. Model Evaluation Metrics

**scikit-learn:**
```python
from sklearn.metrics import r2_score, mean_squared_error, accuracy_score

r2 = r2_score(y_test, y_pred)
mse = mean_squared_error(y_test, y_pred)
```

**Seeknal:**
Metrics computation bisa di-integrasikan sebagai pipeline node:
```python
from seeknal import transform

@transform
def evaluate_model(predictions, actuals):
    from sklearn.metrics import r2_score, mean_squared_error
    
    metrics = {
        'r2_score': r2_score(actuals, predictions),
        'mse': mean_squared_error(actuals, predictions),
        'rmse': np.sqrt(mean_squared_error(actuals, predictions))
    }
    
    # Save metrics to metadata store
    return pd.DataFrame([metrics])
```

---

### 4. Regression Model di Production

**Complete Seeknal Pipeline untuk Regression:**
```yaml
# seeknal_project.yml
project:
  name: house_price_prediction
  version: 1.0.0

# pipelines/price_prediction.yml
pipeline:
  name: price_prediction
  nodes:
    - name: load_data
      type: source
      config: sources/boston_housing.yml
    
    - name: feature_engineering
      type: transform
      depends_on: [load_data]
      config: transforms/features.py
    
    - name: train_features
      type: feature_group
      depends_on: [feature_engineering]
      config: feature_groups/training.yml
    
    - name: model_training
      type: transform
      depends_on: [train_features]
      config: transforms/train_model.py
    
    - name: metrics
      type: transform
      depends_on: [model_training]
      config: transforms/evaluate.py
```

---

## Production Context

| ML Step | scikit-learn (Development) | Seeknal (Production) |
|---------|---------------------------|---------------------|
| Train-test split | `train_test_split()` | Point-in-time joins (no data leakage) |
| Feature engineering | Manual pandas | Feature Group pipeline (reproducible) |
| Cross-validation | `cross_val_score()` | Time-series CV dengan feature store |
| Model training | `model.fit()` | Python transform node |
| Evaluation | `r2_score()`, `accuracy_score()` | Pipeline node + metadata tracking |
| Model serving | `model.predict()` | Online feature store + model endpoint |

---

## Hands-on di Seeknal

1. **Clone repo:**
   ```bash
   git clone https://github.com/rebekz/seeknal-getting-started.git
   cd seeknal-getting-started
   ```

2. **Modul yang relevan:**
   - **Modul 6**: Feature Engineering for ML (RFM, point-in-time joins, SOA)
   - **Modul 8**: Production Patterns (deployment, monitoring)

3. **Challenge:**
   - Gunakan Boston Housing dataset
   - Definisikan feature group untuk housing features
   - Implementasikan point-in-time join untuk menghindari data leakage
   - Buat Python transform untuk model training dan evaluation
   - Track metrics di pipeline metadata

---

## Key Takeaway

> **scikit-learn = Model Development**  
> **Seeknal = ML Pipeline & Feature Management**
>
> Di development, kamu fokus pada:
> - Memilih algoritma yang tepat
> - Tuning hyperparameter
> - Evaluasi model performance
>
> Di production dengan Seeknal, kamu fokus pada:
> - **Feature consistency** (point-in-time correctness)
> - **Pipeline reproducibility** (feature store)
> - **Real-time serving** (online store)
> - **Monitoring** (drift detection, metrics tracking)
>
> Seeknal tidak menggantikan scikit-learn — Seeknal **mengorkestrasikan** scikit-learn models dalam production pipeline.
