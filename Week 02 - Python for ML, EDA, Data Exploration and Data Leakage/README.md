![Week 02: Python for ML, EDA and Data Preparation](../assets/week02-banner.svg)

# Week 02: Python for ML, EDA and Data Preparation

A 90-minute hands-on session on the Python tools used in machine learning, and on how to explore and prepare data for modelling. Basic Python is enough; NumPy and pandas are introduced from the beginning.

## Learning objectives

By the end of this session, you should be able to:

|  | Objective |
|---|---|
| ☐ | Create and manipulate NumPy arrays and pandas DataFrames: indexing, filtering, grouping and creating columns. |
| ☐ | Inspect a dataset: shape, data types, missing values and summary statistics. |
| ☐ | Draw and interpret histograms, box plots, scatter plots and correlation matrices. |
| ☐ | Split data into training, validation and test sets, and handle missing values, categorical features and feature scaling. |

## Topics covered

1. **Python for machine learning:** the NumPy, pandas, Matplotlib and scikit-learn stack, NumPy arrays (shape, slicing, vectorised operations, random seeds), pandas Series and DataFrames, selecting, filtering and grouping data, and data types.
2. **Exploratory data analysis (EDA):** the EDA cycle, first look at the data, missing values, summary statistics and outliers, visualization, correlation, and writing reproducible EDA with insights.
3. **Data preparation:** train, validation and test splits, imputing missing values, encoding categorical features, scaling numerical features, and learning every preparation step from the training set only.
4. **Key takeaways:** a recap of the vocabulary and the recommended order of work.

## Session plan (90 minutes)

| Time | Activity |
|---|---|
| 00–05 | Warm-up: What could go wrong with this dataset? |
| 05–25 | Python for ML: NumPy and pandas essentials |
| 25–40 | Exploratory data analysis |
| 40–60 | Data preparation |
| 60–80 | Hands-on lab and selected exercises |
| 80–90 | Recap and questions |

## Materials

| Material | Where to find it |
|---|---|
| Slides | [Week 02 slides](https://vintelligence-internal-training.vercel.app/weeks/w02/#1) |
| Lecture notes and practice workbook (PDF) | [W02_Python_for_ML_and_Data_Prep.pdf](W02_Python_for_ML_and_Data_Prep.pdf) |
| In Class Notebook | [W02_Tutorial.ipynb](W02_Tutorial.ipynb) or [Open in Google Colab](https://colab.research.google.com/drive/1ILP8ia4nOFBsfFCSq4ixyXqTmOJM5OI8?usp=sharing) |
| Tutorial dataset (CSV) | [dataset/apartments.csv](dataset/apartments.csv) |
| Lab Notebook | [W02_Lab.ipynb](W02_Lab.ipynb) or [Open in Google Colab](https://colab.research.google.com/drive/1t3DBn10rs6qBoAvGXUB8MH18iJ4qwcG8?usp=sharing) |
| Lab dataset (CSV) | [dataset/student_performance.csv](dataset/student_performance.csv) |

> **Note:** `apartments.csv` is a fictional dataset generated for this tutorial. The code examples in the PDF load it with `pd.read_csv("dataset/apartments.csv")`. If you work in Google Colab, upload the file first or adjust the path.

## Readings

- [NumPy: the absolute basics for beginners](https://numpy.org/doc/stable/user/absolute_beginners.html)
- [10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html)
- [Matplotlib: Quick start guide](https://matplotlib.org/stable/users/explain/quick_start.html)
- [scikit-learn: Preprocessing data](https://scikit-learn.org/stable/modules/preprocessing.html)

## How to use these materials

1. **PDF:** open the PDF to read along. Part I covers the theory with code, Part II is the hands-on lab, and Part III is the practice workbook (Exercises A–E). The answer key is in the appendix at the end.
2. **Run the code:** every code block can be run in order in one notebook, and the printed outputs in the PDF come from the same code.
3. **During class:** follow Part I with the session and work on the lab.
4. **After class:** complete the exercises on your own.
5. **Check your work last:** use the answer key only after you have attempted the exercises.
