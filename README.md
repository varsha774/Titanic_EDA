# Titanic Exploratory Data Analysis

## Project overview
A beginner-friendly exploratory analysis of 891 Titanic passenger records: loading, cleaning, grouping, visualising and summarising the data.

## Objectives
- Inspect and clean the dataset.
- Compare survival by gender, class, age, port, fare and family size.
- Present three evidence-based findings.

## Technologies used
Python, Pandas, NumPy, Matplotlib, Seaborn and Jupyter Notebook (all free).

## Dataset source
https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv

## Files
| File | Contents |
|---|---|
| `Titanic_EDA.ipynb` | Analysis with code, tables and charts |
| `titanic.csv` | Original data (unchanged) |
| `titanic_cleaned.csv` | Cleaned data, created by the notebook |
| `findings_summary.md` | Three findings |
| `requirements.txt` | Python libraries |

## How to run
Install Python 3.10 or newer, open a terminal in this folder, then:

```bash
python -m venv .venv
# Windows:      .venv\Scripts\activate
# macOS/Linux:  source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook Titanic_EDA.ipynb
```

In Jupyter choose **Kernel > Restart Kernel and Run All Cells**.

## Main findings
1. **Gender: female passengers survived far more often.** 233 of 314 female passengers survived (74.20%), compared with 109 of 577 male passengers (18.89%), a gap of 55.31 percentage points.
2. **Passenger class: first class had the highest survival rate.** 136 of 216 first-class passengers survived (62.96%), compared with 87 of 184 in second class (47.28%) and 119 of 491 in third class (24.24%).
3. **Family size: small families did better than solo travellers and large families.** 169 of 292 passengers in families of 2 to 4 survived (57.88%), compared with 163 of 537 travelling alone (30.35%) and 10 of 62 in families of 5 or more (16.13%).

These are associations, not proof of cause.

## Upload to GitHub
**Website (easiest):**
1. Sign in at github.com (a free account is enough).
2. Click **+ > New repository**, name it `Titanic_EDA`, and leave **Add a README file** unticked.
3. Click **uploading an existing file**, drag in all the files from this folder, and click **Commit changes**.

**Command line (needs Git):**
```bash
git init
git add README.md Titanic_EDA.ipynb titanic.csv titanic_cleaned.csv findings_summary.md requirements.txt
git commit -m "Add Titanic EDA project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/Titanic_EDA.git
git push -u origin main
```
Replace `YOUR-USERNAME` with your GitHub username. Create the repository on GitHub first, left empty.
