# Topic 6: Data Wrangling — Join, Combine, and Reshape

## Learning Outcomes

Setelah menyelesaikan topik ini, kamu akan mampu:
- Menggunakan **Hierarchical Indexing** untuk bekerja dengan multi-level data
- Melakukan **Database-Style Joins** (inner, outer, left, right)
- Menggabungkan data dengan **Concatenation** dan **Combine First**
- Mereshape data dengan **Stack/Unstack** dan **Pivot/Melt**

---

## Outline

1. [Hierarchical Indexing](#hierarchical-indexing)
2. [Combining and Merging Datasets](#combining-and-merging-datasets)
3. [Reshaping and Pivoting](#reshaping-and-pivoting)

---

## Hierarchical Indexing

Hierarchical indexing memungkinkan multiple index levels pada satu axis di pandas. Ini berguna untuk bekerja dengan data dimensi tinggi dalam bentuk lower-dimensional.

### Creating MultiIndex

```python
import pandas as pd
import numpy as np

# Create Series with MultiIndex
data = pd.Series(
    np.random.randn(10),
    index=[
        ['a', 'a', 'a', 'b', 'b', 'b', 'c', 'c', 'd', 'd'],
        [1, 2, 3, 1, 2, 3, 1, 2, 2, 3]
    ]
)
print(data)
```

### Reordering and Sorting Levels

```python
# Swap levels
swapped = data.swaplevel('key1', 'key2')

# Sort by level
sorted_data = data.sort_index(level=0)
```

### Summary Statistics by Level

```python
# Aggregate by level
aggregated = data.groupby(level=0).sum()
aggregated = data.sum(level=0)  # Alternative
```

---

## Combining and Merging Datasets

### Database-Style DataFrame Joins (`merge`)

```python
# Inner join (default)
merged = pd.merge(df1, df2, on='key')

# Outer join
merged = pd.merge(df1, df2, on='key', how='outer')

# Left join
merged = pd.merge(df1, df2, on='key', how='left')

# Right join
merged = pd.merge(df1, df2, on='key', how='right')

# Merge on multiple keys
merged = pd.merge(df1, df2, on=['key1', 'key2'])

# Merge with different key names
merged = pd.merge(df1, df2, left_on='lkey', right_on='rkey')
```

### Concatenating Along an Axis (`concat`)

```python
# Concatenate vertically (axis=0)
combined = pd.concat([df1, df2, df3])

# Concatenate horizontally (axis=1)
combined = pd.concat([df1, df2], axis=1)

# Inner join (intersection of indexes)
combined = pd.concat([df1, df2], axis=1, join='inner')

# Ignore original index
combined = pd.concat([df1, df2], ignore_index=True)

# Add hierarchical index
combined = pd.concat([df1, df2], keys=['x', 'y'])
```

### Combining Data with Overlap (`combine_first`)

```python
# Fill missing values in 'a' with values from 'b'
result = a.combine_first(b)
```

---

## Reshaping and Pivoting

### Stack and Unstack

```python
# Stack: columns → rows
stacked = df.stack()

# Unstack: rows → columns
unstacked = stacked.unstack()

# Unstack specific level
unstacked = stacked.unstack('state')
```

### Pivoting "Long" to "Wide" Format

```python
# Pivot
pivoted = long_data.pivot(index='date', columns='item', values='value')

# Pivot with multiple value columns
pivoted = long_data.pivot(index='date', columns='item')
```

### Pivoting "Wide" to "Long" Format (`melt`)

```python
# Melt: wide → long
melted = pd.melt(
    wide_data,
    id_vars=['id'],
    value_vars=['A', 'B', 'C'],
    var_name='variable',
    value_name='value'
)
```

---

## File Praktikum

| File | Deskripsi |
|------|-----------|
| [notebook-06-practice.ipynb](notebook-06-practice.ipynb) | Hands-on terbimbing untuk semua konsep |
| [exercise-06.ipynb](exercise-06.ipynb) | Latihan mandiri dengan instruksi |
| [seeknal-connection.md](seeknal-connection.md) | Hubungan konsep dengan Seeknal platform |

---

## Practice Challenge

> **Case**: Dataset employee attrition memiliki 34 kolom dan 2940 baris.
>
> **Task**: Lakukan analisis untuk melihat rata-rata `DailyRate` dan `MonthlyRate` untuk setiap `Department`. Data juga dibagi per `Attrition` status.
>
> **Implementasikan menggunakan pivot dengan Python!**

---

## References

1. McKinney, Wes. *Python for Data Analysis* (3rd ed.). Ch. 8.
2. [Pandas Merge Tutorial](https://pandas.pydata.org/docs/user_guide/merging.html)
3. [Seeknal Documentation](https://github.com/mta-tech/seeknal)
