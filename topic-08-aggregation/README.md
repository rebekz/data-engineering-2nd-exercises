# Topic 8: Data Aggregation and Group Operations

## Learning Outcomes

Setelah menyelesaikan topik ini, kamu akan mampu:
- Melakukan **Group Operations** dengan berbagai jenis group keys
- Mengaplikasikan **Data Aggregation** (single dan multiple functions)
- Membuat **Pivot Tables** dan **Cross-Tabulation**

---

## Outline

1. [Group Operations](#group-operations)
2. [Data Aggregation](#data-aggregation)
3. [Pivot Tables and Cross-Tabulation](#pivot-tables-and-cross-tabulation)

---

## Group Operations

### Basic GroupBy

```python
grouped = df.groupby('key')
grouped = df.groupby(['key1', 'key2'])
```

### Iterating Over Groups

```python
for name, group in df.groupby('key'):
    print(name)
    print(group)
```

### Selecting a Column or Subset

```python
df.groupby('key')['data1'].mean()
df.groupby('key')[['data1', 'data2']].mean()
```

### Grouping with Dictionaries and Series

```python
# Group by dictionary mapping
mapping = {'a': 'red', 'b': 'red', 'c': 'blue', 'd': 'blue'}
by_column = people.groupby(mapping, axis=1)

# Group by Series
by_series = people.groupby(mapping_series, axis=1)
```

### Grouping with Functions

```python
# Group by length of index
grouped = people.groupby(len)

# Group by index level
grouped = df.groupby(level='city', axis=0)
```

---

## Data Aggregation

### Built-in Aggregation Methods

```python
grouped.agg('mean')
grouped.agg(['mean', 'std', 'min', 'max'])
```

### Custom Aggregation Functions

```python
def peak_to_peak(arr):
    return arr.max() - arr.min()

grouped.agg(peak_to_peak)
```

### Column-Wise and Multiple Function Application

```python
# Different functions for different columns
grouped.agg({'tip_pct': 'mean', 'size': 'sum'})

# Multiple functions per column
grouped.agg({
    'tip_pct': ['mean', 'std', 'max'],
    'size': ['sum', 'mean']
})
```

### Returning Aggregated Data Without Row Indexes

```python
grouped.agg('mean', as_index=False)
# or
grouped.agg('mean').reset_index()
```

---

## Pivot Tables and Cross-Tabulation

### Pivot Table

```python
# Basic pivot table
pivot = df.pivot_table(
    values='tip_pct',
    index='day',
    columns='smoker',
    aggfunc='mean'
)

# With margins (totals)
pivot = df.pivot_table(
    values='tip_pct',
    index=['day', 'time'],
    columns='smoker',
    aggfunc='mean',
    margins=True
)

# Multiple aggfunc
pivot = df.pivot_table(
    values=['tip_pct', 'size'],
    index='day',
    columns='smoker',
    aggfunc={'tip_pct': 'mean', 'size': 'sum'}
)
```

### Cross-Tabulation

```python
# Basic crosstab
ct = pd.crosstab(df['column1'], df['column2'])

# With margins
ct = pd.crosstab(df['column1'], df['column2'], margins=True)

# Normalized crosstab
ct = pd.crosstab(df['column1'], df['column2'], normalize='index')
```

---

## File Praktikum

| File | Deskripsi |
|------|-----------|
| [notebook-08-practice.ipynb](notebook-08-practice.ipynb) | Hands-on terbimbing untuk semua konsep |
| [exercise-08.ipynb](exercise-08.ipynb) | Latihan mandiri dengan instruksi |
| [seeknal-connection.md](seeknal-connection.md) | Hubungan konsep dengan Seeknal platform |

---

## Practice Challenge

> **Case**: Dataset employee attrition memiliki 34 kolom dan 2940 baris.
>
> **Task**: Lakukan analisis untuk melihat rata-rata umur employee di setiap departemen.
>
> **Gunakan groupby untuk melakukan analisis!**

---

## References

1. McKinney, Wes. *Python for Data Analysis* (3rd ed.). Ch. 10.
2. [Pandas GroupBy Documentation](https://pandas.pydata.org/docs/user_guide/groupby.html)
3. [Pandas Pivot Table Documentation](https://pandas.pydata.org/docs/user_guide/reshaping.html#pivot-tables)
