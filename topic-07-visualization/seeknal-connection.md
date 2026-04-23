# Topic 7: Koneksi dengan Seeknal - Plotting & Visualization

## Overview

Di topik ini kamu belajar **Data Visualization** dengan:
- **matplotlib**: Low-level control (figures, subplots, annotations, saving)
- **pandas plotting**: Quick built-in plots (line, bar, stacked)
- **seaborn**: High-level statistical plots (bar, scatter, histogram, density)

Visualization di Data Engineering context tidak hanya untuk EDA — juga untuk **monitoring pipeline**, **data quality dashboards**, dan **semantic layer metrics**.

---

## Seeknal Equivalent

### 1. Visualisasi di Pipeline Development (EDA Phase)

**pandas + matplotlib/seaborn:**
```python
import matplotlib.pyplot as plt
import seaborn as sns

# EDA visualization
sns.histplot(data['column'], bins=50)
plt.show()
```

**Seeknal:**
Seeknal adalah **backend pipeline platform**, bukan visualization tool. Tapi kamu bisa:

#### a) Profiling dengan `seeknal profile`
```bash
seeknal profile source_name --output profile_report.html
```

Ini menghasilkan data profiling report (similar to pandas-profiling) yang bisa divisualisasikan.

#### b) Python Transform dengan Visualization Output
```python
from seeknal import transform
import matplotlib.pyplot as plt

@transform(output_type="artifact")
def generate_distribution_plot(data):
    fig, ax = plt.subplots()
    data['column'].hist(bins=50, ax=ax)
    plt.savefig('output/distribution.png')
    return data
```

**Referensi:**
- [seeknal-getting-started: Modul 3 - Data Quality & Testing](https://github.com/rebekz/seeknal-getting-started/tree/main/docs/tutorial)
- `seeknal/rules/` dan `seeknal/profiles/` — Data quality & profiling

---

### 2. Semantic Layer & Business Metrics Visualization

Di Seeknal, hasil aggregation dan metrics bisa di-expose ke **BI tools** (Tableau, Looker, Metabase) untuk visualisasi.

**pandas:**
```python
metrics = df.groupby('department')['sales'].sum()
metrics.plot(kind='bar')
```

**Seeknal (Semantic Model + Exposure):**
```yaml
# semantic_models/monthly_sales.yml
semantic_model:
  name: monthly_sales
  description: Monthly sales metrics by department
  metrics:
    - name: total_sales
      type: sum
      column: amount
    - name: avg_order_value
      type: avg
      column: amount
```

```yaml
# exposures/sales_dashboard.yml
exposure:
  name: sales_dashboard
  type: dashboard
  description: Sales metrics visualization
  depends_on:
    - ref('monthly_sales')
```

**Referensi:**
- [seeknal-getting-started: Modul 7 - Semantic Layer & Metrics](https://github.com/rebekz/seeknal-getting-started/tree/main/docs/tutorial)
- `seeknal/semantic_models/` dan `seeknal/exposures/`

---

### 3. Feature Visualization untuk ML

**seaborn scatter/regression plot:**
```python
sns.regplot(x='feature', y='target', data=df)
```

**Seeknal Feature Engineering:**
```python
from seeknal import feature_group

@feature_group
def customer_features(transactions):
    return transactions.groupby('customer_id').agg({
        'amount': ['sum', 'mean', 'count'],
        'transaction_date': 'max'
    })
```

Feature group ini menghasilkan feature matrix yang bisa di-visualisasikan dengan matplotlib/seaborn untuk **feature importance analysis**.

**Referensi:**
- [seeknal-getting-started: Modul 6 - Feature Engineering for ML](https://github.com/rebekz/seeknal-getting-started/tree/main/docs/tutorial)

---

## Production Context

| Visualization Need | Tool di Development | Tool di Production |
|-------------------|---------------------|-------------------|
| EDA / Data Understanding | matplotlib, seaborn, pandas | Seeknal profile + Python artifacts |
| Business Metrics Dashboard | matplotlib (static) | BI tools ← Seeknal semantic models |
| Data Quality Monitoring | Manual plotting | Seeknal rules + automated alerts |
| Feature Analysis | seaborn pairplot, regplot | Seeknal feature store + ML monitoring |

---

## Hands-on di Seeknal

1. **Clone repo:**
   ```bash
   git clone https://github.com/rebekz/seeknal-getting-started.git
   cd seeknal-getting-started
   ```

2. **Modul yang relevan:**
   - **Modul 3**: Data Quality & Testing (profiling, rules)
   - **Modul 7**: Semantic Layer & Metrics (business metrics exposure)
   - **Modul 6**: Feature Engineering (feature group visualization)

3. **Challenge:**
   - Gunakan dataset dari Topic 7 (tips atau employee)
   - Buat Seeknal profile untuk data quality overview
   - Definisikan semantic model untuk metrics aggregation
   - Generate exposure untuk BI dashboard
   - Buat Python transform yang menghasilkan plot artifact

---

## Key Takeaway

> **Visualization = Bridge antara Data & Decision Making**
>
> Di development, kamu pakai matplotlib/seaborn untuk **memahami data**.
> Di production dengan Seeknal, visualization terjadi melalui:
> - **Profiling reports** untuk data quality
> - **Semantic models** untuk business metrics
> - **Feature store** untuk ML feature monitoring
>
> Seeknal tidak menggantikan matplotlib/seaborn — Seeknal **menyediakan data yang sudah bersih dan terstruktur** untuk divisualisasikan.
