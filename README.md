# Netflix Movies and TV Shows — Data Cleaning with Pandas

A hands-on data cleaning project using **Python** and **Pandas** on the *Netflix Movies and TV Shows* dataset from Kaggle (`netflix_titles.csv`). 

Rather than blindly dropping rows with `dropna()`, this project focuses on inspecting missing values and anomalies column by column to make deliberate, data-preserving decisions.

---

## Project Overview

* **Original dataset:** `netflix_titles.csv` (8,807 rows, 12 columns)
* **Cleaned dataset:** `netflix_titles_cleaned.csv` (8,807 rows, 14 columns — **0 rows lost**)
* **Tools used:** Python, Pandas, Regular Expressions (`re`), Jupyter Notebook

---

## Data Cleaning Steps & Decisions

### 1. Exploratory Data Analysis (EDA)
Inspected the structure, data types, and missing values using `.head()`, `.info()`, `.describe()`, and `.isnull().sum()`.

Initial missing values found:
| Column | Missing Values |
| :--- | :---: |
| `director` | 2,634 |
| `cast` | 825 |
| `country` | 831 |
| `date_added` | 10 |
| `rating` | 4 |
| `duration` | 3 |

### 2. Fixing Shifted Data (`duration` & `rating`)
Before deleting the 3 rows with missing `duration`, manual filtering (`df[df["duration"].isnull()]`) revealed a data entry error: for three Louis C.K. titles (*Louis C.K. 2017*, *Louis C.K.: Hilarious*, and *Louis C.K.: Live at the Comedy Store*), the duration values (`74 min`, `84 min`, `66 min`) were accidentally shifted into the `rating` column.
* Used `.loc` to move those values back to `duration`.
* Set the corresponding `rating` fields to `"Unknown"`.

### 3. Handling Missing Values
* **`director`, `cast`, `country`, and `rating`:** Filled missing values with `"Unknown"` using `.fillna()` to preserve nearly 3,000+ valid catalog entries.
* **`date_added`:** Manual inspection showed the 10 missing rows belonged to valid, well-known TV shows (e.g., *Friends*, *Frasier*, *Gunslinger Girl*). These rows were kept and left as `NaT` (*Not a Time*) during datetime conversion to avoid losing valid data.

### 4. Data Type Conversion (`date_added`)
Stripped leading/trailing whitespace and converted `date_added` from text to proper datetime format:
```python
df["date_added"] = pd.to_datetime(df["date_added"].str.strip(), errors="coerce")
https://roadmap.sh/projects/cleaning-netflix-dataset
