# Topic 10: Data Analytics and Visualization Case Studies

## Learning Outcomes

Setelah menyelesaikan topik ini, kamu akan mampu:
- Menerapkan **end-to-end data analysis workflow** pada real-world datasets
- Melakukan **EDA, preprocessing, visualization, modelling, dan evaluation**
- Mengintegrasikan semua skill dari Topic 6-9

---

## Outline

1. [Case Study 1: Boston Housing (Regression)](#case-study-1-boston-housing)
2. [Case Study 2: Employee Attrition (EDA + Classification)](#case-study-2-employee-attrition)

---

## Case Study 1: Boston Housing

### Problem
Prediksi harga rumah di Boston berdasarkan 13 feature variables.

### Dataset
- 506 samples
- 13 features (RM, LSTAT, CRIM, ZN, etc.)
- Target: MEDV (Median value of owner-occupied homes)

### Workflow

```
1. Import Libraries & Load Dataset
2. Dataset Description
3. Data Preprocessing (check missing values)
4. Data Visualization (distribution, correlation, scatter plots)
5. Feature Selection (based on correlation)
6. Preparation and Splitting (train-test split)
7. Training Model (Linear Regression)
8. Model Evaluation (RMSE, R2-score)
```

### Key Insights
- **RM** (average number of rooms) memiliki korelasi positif kuat dengan harga
- **LSTAT** (% lower status population) memiliki korelasi negatif kuat
- Feature selection penting untuk menghindari multicollinearity

---

## Case Study 2: Employee Attrition

### Problem
Identifikasi faktor yang menyebabkan employee attrition.

### Dataset
- 2940 rows, 34 features
- Target: Attrition (Yes/No)
- Created by IBM data scientists

### Workflow

```
1. Import Libraries & Load Dataset
2. Dataset Information (head, info, describe)
3. Data Preprocessing (check missing values, drop irrelevant columns)
4. Data Visualization (categorical vs attrition, numerical vs attrition)
5. Feature Engineering (encoding, scaling)
6. Model Training (Decision Tree)
7. Model Evaluation (accuracy, precision, recall, F1)
```

### Key Insights
- Employee cenderung keluar jika sering overtime dan status single
- Employee cenderung loyal jika age lebih tua, daily rate lebih tinggi, dan monthly income lebih tinggi

---

## File Praktikum

| File | Deskripsi |
|------|-----------|
| [notebook-10-boston-housing.ipynb](notebook-10-boston-housing.ipynb) | End-to-end regression case study |
| [notebook-10-employee-attrition.ipynb](notebook-10-employee-attrition.ipynb) | End-to-end EDA + classification case study |
| [seeknal-connection.md](seeknal-connection.md) | Hubungan case study dengan Seeknal pipeline |

---

## Practice Challenge

> **Case**: Data analytics dan visualization dapat diaplikasikan ke berbagai masalah di dunia bisnis.
>
> **Task**: Coba jelaskan beberapa masalah bisnis yang dapat diselesaikan dengan data analytics!

---

## References

1. McKinney, Wes. *Python for Data Analysis* (3rd ed.). Ch. 6.
2. [Boston Housing Dataset - scikit-learn](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_boston.html)
3. [Employee Attrition Dataset - Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)
