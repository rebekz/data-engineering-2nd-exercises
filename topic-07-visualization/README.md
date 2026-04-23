# Topic 7: Plotting and Visualization

## Learning Outcomes

Setelah menyelesaikan topik ini, kamu akan mampu:
- Membuat visualisasi dengan **matplotlib** (figures, subplots, annotations)
- Membuat plot sederhana dengan **pandas built-in plotting**
- Membuat statistical plots dengan **seaborn**
- Menyimpan plot ke file

---

## Outline

1. [Plotting with matplotlib](#plotting-with-matplotlib)
2. [Plotting with pandas](#plotting-with-pandas)
3. [Plotting with seaborn](#plotting-with-seaborn)

---

## Plotting with matplotlib

### Import Convention

```python
import matplotlib.pyplot as plt
import numpy as np
```

### Figures and Subplots

```python
# Create figure
fig = plt.figure(figsize=(10, 6))

# Add subplots
ax1 = fig.add_subplot(2, 2, 1)  # 2x2 grid, position 1
ax2 = fig.add_subplot(2, 2, 2)
ax3 = fig.add_subplot(2, 2, 3)

# Easier way
fig, axes = plt.subplots(2, 2, figsize=(10, 6))
```

### Adjusting Spacing

```python
plt.subplots_adjust(wspace=0.3, hspace=0.3)
```

### Colors, Markers, and Line Styles

```python
ax.plot(x, y, linestyle='--', color='green', marker='o')
# Shorthand
ax.plot(x, y, 'g--o')
```

### Ticks, Labels, and Legends

```python
# Set ticks
ax.set_xticks([0, 250, 500, 750, 1000])
ax.set_xticklabels(['zero', 'two-fifty', 'five-hundred', 
                    'seven-fifty', 'thousand'], rotation=30)

# Labels and title
ax.set_xlabel('X Axis Label')
ax.set_ylabel('Y Axis Label')
ax.set_title('Plot Title')

# Legend
ax.plot(x, y1, label='Line 1')
ax.plot(x, y2, label='Line 2')
ax.legend()
```

### Annotations

```python
ax.annotate('Important Point', xy=(x_coord, y_coord),
            xytext=(x_text, y_text),
            arrowprops=dict(facecolor='black', shrink=0.05))
```

### Saving Plots

```python
fig.savefig('figure.png', dpi=400, bbox_inches='tight')
fig.savefig('figure.svg')  # Vector format
```

---

## Plotting with pandas

### Line Plot

```python
# Series plot
s.plot()

# DataFrame plot (multiple lines)
df.plot()
```

### Bar Plot

```python
# Vertical bar plot
s.plot.bar()

# Horizontal bar plot
s.plot.barh()

# Stacked bar plot
df.plot.bar(stacked=True)

# Normalized stacked bar plot
df_norm = df.div(df.sum(1), axis=0)
df_norm.plot.barh(stacked=True)
```

---

## Plotting with seaborn

### Import

```python
import seaborn as sns
```

### Bar Plot

```python
sns.barplot(x='day', y='tip_pct', data=tips)

# Bar plot with hue
sns.barplot(x='day', y='tip_pct', hue='time', data=tips)
```

### Scatterplot

```python
sns.regplot(x='feature', y='target', data=df)
```

### Histogram and Density Plot

```python
# Histogram
sns.histplot(tips['tip_pct'], bins=50, kde=True)

# Density plot
sns.kdeplot(tips['tip_pct'])
```

---

## File Praktikum

| File | Deskripsi |
|------|-----------|
| [notebook-07-practice.ipynb](notebook-07-practice.ipynb) | Hands-on terbimbing untuk semua konsep |
| [exercise-07.ipynb](exercise-07.ipynb) | Latihan mandiri dengan instruksi |
| [seeknal-connection.md](seeknal-connection.md) | Hubungan konsep dengan Seeknal platform |

---

## Practice Challenge

> **Case**: Dataset employee attrition memiliki 34 kolom dan 2940 baris.
>
> **Task**: Lihat rata-rata `MonthlyRate` untuk gender berbeda. Untuk setiap gender, lihat juga perbedaan antara employee dengan `Attrition = No` dan `Attrition = Yes`.
>
> **Buat barplots menggunakan seaborn!**

---

## References

1. McKinney, Wes. *Python for Data Analysis* (3rd ed.). Ch. 9.
2. [Matplotlib Documentation](https://matplotlib.org/stable/contents.html)
3. [Seaborn Documentation](https://seaborn.pydata.org/)
