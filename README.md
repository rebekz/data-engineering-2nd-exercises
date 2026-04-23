# Data Engineering: Second Half - Praktikum Mandiri

Materi praktikum ini dibuat berdasarkan konten dari **NotebookLM: "Data Engineering Second Half"** yang mencakup 5 topik utama dalam Data Engineering Programming menggunakan Python.

## Daftar Topik

| Topik | Judul | Fokus |
|-------|-------|-------|
| 6 | [Data Wrangling: Join, Combine, and Reshape](./topic-06-data-wrangling/) | pandas: merge, concat, pivot, melt, stack/unstack |
| 7 | [Plotting and Visualization](./topic-07-visualization/) | matplotlib, pandas plotting, seaborn |
| 8 | [Data Aggregation and Group Operations](./topic-08-aggregation/) | groupby, agg, pivot_table, crosstab |
| 9 | [Introduction to Modelling Libraries in Python](./topic-09-modelling/) | scikit-learn: regression & classification |
| 10 | [Data Analytics and Visualization Case Studies](./topic-10-case-studies/) | Boston Housing (regression), Employee Attrition (EDA) |

## Struktur Setiap Topik

Setiap folder topik memiliki struktur:

```
topic-XX-nama/
├── README.md              # Materi teori dan penjelasan konsep
├── notebook-XX-practice.ipynb   # Notebook praktik terbimbing (hands-on)
├── exercise-XX.ipynb      # Exercise mandiri dengan instruksi
└── seeknal-connection.md  # Hubungan konsep dengan Seeknal platform
```

## Persiapan Environment

### Requirements

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Menjalankan Notebook

```bash
jupyter notebook
```

## Koneksi dengan Seeknal

Di setiap topik, kamu akan menemukan file `seeknal-connection.md` yang menjelaskan:
- **Bagaimana konsep yang dipelajari di Python/pandas diterapkan di production**
- **Equivalent operation di Seeknal platform**
- **Referensi ke repo [seeknal-getting-started](https://github.com/rebekz/seeknal-getting-started)**
- **Contoh kode YAML/Python API Seeknal**

Seeknal adalah platform all-in-one untuk Data & AI/ML Engineering yang memungkinkan:
- Definisi pipeline dalam YAML atau Python
- Transformasi data dengan SQL dan Python
- Feature store untuk ML (point-in-time joins)
- Materialisasi output ke PostgreSQL dan Apache Iceberg

## Target Peserta

- **Level**: Beginner
- **Prasyarat**: Sudah menguasai dasar Python dan pandas (Topic 1-5)
- **Durasi perkiraan**: 4-5 jam per topik (termasuk exercise mandiri)

## Referensi Utama

1. McKinney, Wes. *Python for Data Analysis: Data Wrangling with Pandas, NumPy, and IPython* (3rd ed.). O'Reilly Media, 2022.
2. Navlani, Avinash, et al. *Python Data Analysis* (3rd ed.). Packt Publishing, 2021.
3. [Seeknal Documentation](https://github.com/mta-tech/seeknal)
4. [Seeknal Getting Started Tutorial](https://github.com/rebekz/seeknal-getting-started)

---

*Dibuat untuk praktikum mandiri Data Engineering Programming.*
