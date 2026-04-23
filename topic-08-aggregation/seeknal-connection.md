# Topic 8: Koneksi dengan Seeknal - Data Aggregation & Group Operations

## Overview

Di topik ini kamu belajar **Data Aggregation** dengan pandas:
- `groupby()` — Split-Apply-Combine
- `agg()` / `aggregate()` — Multiple aggregation functions
- `pivot_table()` — Multi-dimensional aggregation
- `crosstab()` — Frequency table

Aggregation adalah operasi **paling sering** di production data pipelines — dari daily sales reports sampai ML feature computation.

---

## Seeknal Equivalent

### 1. GroupBy Aggregation

**pandas:**
```python
grouped = df.groupby('department')['sales'].agg(['sum', 'mean', 'count'])
```

**Seeknal (SQL Transform):**
```sql
-- seeknal/transforms/department_sales.sql
SELECT
    department,
    SUM(sales) as total_sales,
    AVG(sales) as avg_sales,
    COUNT(*) as transaction_count
FROM {{ ref('transactions') }}
GROUP BY department
```

**Seeknal (Python Transform):**
```python
from seeknal import transform

@transform
def department_sales(transactions):
    return transactions.groupby('department')['sales'].agg([
        ('total_sales', 'sum'),
        ('avg_sales', 'mean'),
        ('transaction_count', 'count')
    ]).reset_index()
```

**Referensi:**
- [seeknal-getting-started: Modul 2 - Data Transformation](https://github.com/rebekz/seeknal-getting-started/tree/main/docs/tutorial)
- `seeknal/transforms/` directory

---

### 2. Pivot Tables

**pandas:**
```python
pivot = df.pivot_table(
    values='tip_pct',
    index='day',
    columns='smoker',
    aggfunc='mean',
    margins=True
)
```

**Seeknal (SQL — manual pivot):**
```sql
SELECT
    day,
    AVG(CASE WHEN smoker = 'Yes' THEN tip_pct END) as smoker_yes,
    AVG(CASE WHEN smoker = 'No' THEN tip_pct END) as smoker_no,
    AVG(tip_pct) as all_smokers
FROM {{ ref('tips') }}
GROUP BY day
```

**Atau dengan Python transform:**
```python
from seeknal import transform

@transform
def tips_pivot(tips):
    return tips.pivot_table(
        values='tip_pct',
        index='day',
        columns='smoker',
        aggfunc='mean',
        margins=True
    )
```

---

### 3. Cross-Tabulation

**pandas:**
```python
ct = pd.crosstab(df['column1'], df['column2'], margins=True)
```

**Seeknal (SQL):**
```sql
SELECT
    column1,
    column2,
    COUNT(*) as frequency
FROM {{ ref('data') }}
GROUP BY column1, column2
```

Atau menggunakan **window functions** untuk advanced cross-tabulation:
```sql
SELECT
    column1,
    column2,
    COUNT(*) as freq,
    COUNT(*) * 100.0 / SUM(COUNT(*)) OVER (PARTITION BY column1) as pct
FROM {{ ref('data') }}
GROUP BY column1, column2
```

---

### 4. Multi-Level Aggregation (Hierarchical)

**pandas:**
```python
result = df.groupby(['region', 'department']).agg({
    'sales': ['sum', 'mean'],
    'customers': 'count'
})
```

**Seeknal (Feature Group untuk ML):**
```python
from seeknal import feature_group

@feature_group
def sales_features(transactions):
    return transactions.groupby(['region', 'department']).agg({
        'sales': ['sum', 'mean'],
        'customers': 'count'
    }).reset_index()
```

Feature groups di Seeknal secara otomatis:
- Materialize ke offline store (Iceberg/PostgreSQL)
- Serve ke online store untuk real-time prediction
- Track point-in-time correctness

**Referensi:**
- [seeknal-getting-started: Modul 6 - Feature Engineering for ML](https://github.com/rebekz/seeknal-getting-started/tree/main/docs/tutorial)

---

### 5. Aggregation tanpa Index (as_index=False)

**pandas:**
```python
result = df.groupby('key', as_index=False).sum()
```

**Seeknal:**
SQL `GROUP BY` secara default mengembalikan flat table (tidak ada hierarchical index), jadi ini adalah default behavior di Seeknal SQL transforms.

---

## Production Context

| pandas Operation | Production Need | Seeknal Solution |
|-----------------|-----------------|------------------|
| `groupby().agg()` | Business reporting | SQL GROUP BY transform |
| `pivot_table()` | Multi-dimensional reports | SQL CASE pivot atau Python transform |
| `crosstab()` | Frequency analysis | SQL GROUP BY + COUNT |
| Multi-level groupby | ML feature computation | Feature Group dengan multiple keys |
| `as_index=False` | Flat output table | SQL default behavior |

---

## Hands-on di Seeknal

1. **Clone repo:**
   ```bash
   git clone https://github.com/rebekz/seeknal-getting-started.git
   cd seeknal-getting-started
   ```

2. **Modul yang relevan:**
   - **Modul 2**: Data Transformation (SQL transforms, aggregation)
   - **Modul 6**: Feature Engineering for ML (feature groups, point-in-time joins)
   - **Modul 7**: Semantic Layer & Metrics (business metrics)

3. **Challenge:**
   - Gunakan dataset employee.csv
   - Buat SQL transform untuk menghitung rata-rata gaji per departemen dan job role
   - Buat pivot table equivalent dengan SQL CASE
   - Definisikan feature group untuk employee attrition prediction
   - Implementasikan cross-tabulation untuk attrition vs department

---

## Key Takeaway

> **Aggregation = Core of Data Engineering**
>
> Dari 80% query di production warehouse adalah aggregation query.
> Skill `groupby`, `pivot_table`, dan `agg` di pandas **langsung transferable** ke:
> - SQL GROUP BY di Seeknal transforms
> - Feature Group di Seeknal ML pipeline
> - Semantic Models untuk business metrics
>
> Perbedaan utama: di Seeknal, aggregation dijalankan **secara otomatis dan terjadwal** sebagai bagian dari pipeline, bukan manual di notebook.
