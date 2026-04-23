# Topic 6: Koneksi dengan Seeknal - Data Wrangling

## Overview

Di topik ini kamu belajar **Data Wrangling** dengan pandas:
- `merge()` — Database-style joins (inner, outer, left, right)
- `concat()` — Concatenate along axis
- `combine_first()` — Fill missing values from another object
- `stack()` / `unstack()` — Reshape between wide and long format
- `pivot()` / `melt()` — Pivoting data

Di production Data Engineering, operasi-operasi ini adalah **fundamental building blocks** dari setiap data pipeline.

---

## Seeknal Equivalent

### 1. Database-Style Joins (`merge`)

**pandas:**
```python
merged = pd.merge(df1, df2, on='key', how='inner')
```

**Seeknal (YAML Transform):**
```yaml
# seeknal/transforms/customer_orders.sql
SELECT
    c.customer_id,
    c.customer_name,
    o.order_id,
    o.total_amount
FROM {{ ref('customers') }} c
JOIN {{ ref('orders') }} o
    ON c.customer_id = o.customer_id
```

Atau dengan **Python decorator API**:
```python
from seeknal import transform

@transform
def customer_orders(customers, orders):
    return customers.merge(orders, on='customer_id', how='inner')
```

**Referensi:**
- [seeknal-getting-started: Modul 2 - Data Transformation](https://github.com/rebekz/seeknal-getting-started/tree/main/docs/tutorial)
- `seeknal/transforms/` — SQL transforms dengan Jinja templating

---

### 2. Concatenating Data (`concat`)

**pandas:**
```python
combined = pd.concat([df1, df2, df3], axis=0, ignore_index=True)
```

**Seeknal:**
- Union operation dalam SQL:
```sql
SELECT * FROM {{ ref('sales_2024_q1') }}
UNION ALL
SELECT * FROM {{ ref('sales_2024_q2') }}
UNION ALL
SELECT * FROM {{ ref('sales_2024_q3') }}
```

- Atau menggunakan **multi-source** dalam pipeline definition:
```yaml
# pipeline.yml
sources:
  - name: quarterly_sales
    type: union
    sources:
      - sales_q1
      - sales_q2
      - sales_q3
```

**Referensi:**
- [seeknal-getting-started: Modul 4 - Advanced Sources & CDC](https://github.com/rebekz/seeknal-getting-started/tree/main/docs/tutorial)

---

### 3. Reshaping: Stack/Unstack & Pivot

**pandas:**
```python
stacked = df.stack()
long_format = df.melt(id_vars=['id'], value_vars=['A', 'B', 'C'])
```

**Seeknal (SQL):**
```sql
-- Equivalent of melt (wide to long)
SELECT id, 'A' as variable, A as value FROM wide_table
UNION ALL
SELECT id, 'B' as variable, B as value FROM wide_table
UNION ALL
SELECT id, 'C' as variable, C as value FROM wide_table
```

**Atau dengan Python transform:**
```python
from seeknal import transform

@transform
def reshape_data(wide_table):
    return wide_table.melt(
        id_vars=['id'],
        value_vars=['A', 'B', 'C'],
        var_name='variable',
        value_name='value'
    )
```

---

### 4. Combining Data with Overlap (`combine_first`)

**pandas:**
```python
result = a.combine_first(b)  # fill NA in a with values from b
```

**Seeknal (SQL COALESCE):**
```sql
SELECT
    COALESCE(a.value, b.value) as value,
    a.timestamp
FROM {{ ref('primary_source') }} a
LEFT JOIN {{ ref('backup_source') }} b
    ON a.timestamp = b.timestamp
```

---

## Production Context

| pandas Operation | Production Need | Seeknal Solution |
|-----------------|-----------------|------------------|
| `merge()` | Join multiple tables | SQL JOIN in transforms |
| `concat()` | Combine partitioned data | UNION ALL, multi-source |
| `stack()`/`unstack()` | Reshape for reporting | SQL pivot/unpivot, Python transforms |
| `pivot()`/`melt()` | Wide/long format conversion | Python transforms, SQL CASE |
| `combine_first()` | Handle missing data from multiple sources | SQL COALESCE, data quality rules |

---

## Hands-on di Seeknal

Setelah menguasai pandas wrangling, coba implementasikan di Seeknal:

1. **Clone repo:**
   ```bash
   git clone https://github.com/rebekz/seeknal-getting-started.git
   cd seeknal-getting-started
   ```

2. **Modul yang relevan:**
   - **Modul 2**: Data Transformation (SQL transforms, Python transforms)
   - **Modul 4**: Advanced Sources & CDC (handling multiple sources)
   - **Modul 5**: DRY Config & Python API (Python decorator transforms)

3. **Challenge:**
   - Ambil dataset employee.csv dari Topic 6
   - Buat pipeline Seeknal yang melakukan join dengan department master data
   - Implementasikan aggregation menggunakan SQL transform
   - Output ke PostgreSQL dan Iceberg

---

## Key Takeaway

> **pandas = Eksplorasi & Prototyping**  
> **Seeknal = Production Pipeline**
>
> Konsep yang sama (join, reshape, combine) berlaku di kedua dunia. Skill pandas yang kamu pelajari langsung transferable ke Seeknal — bedanya di Seeknal pipeline-nya reproducible, terdokumentasi, dan production-ready.
