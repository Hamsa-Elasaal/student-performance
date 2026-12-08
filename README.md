![Distribution of final grades for 395 students](<WhatsApp Image 2026-12-08 at 12.24.51 AM.jpeg>)

# Student Performance Analysis

## The question

Which factors relate to student performance (grades)?

## The data

395 Portuguese secondary students from two schools, public as the UCI Student Performance dataset. The CSV is **not included**.

## The method

Exploratory analysis in Python (the steps follow the order of the notebook):

1. **Understand the data.** Shape, column types, and a split into numeric and categorical columns.
2. **Clean.** Checked missing values and duplicate rows, trimmed and lowercased the text columns. Categorical columns stay as text, since this is analysis and not modelling.
3. **Describe.** Mean, median, mode, standard deviation, variance, skewness and kurtosis for the numeric columns, plus percentiles and IQR for the grades, absences, age and study time.
4. **Check outliers.** IQR rule and box plots for age, G1, G2, G3 and absences. All were kept: zero grades and long absences are real cases, not errors.
5. **Categorical variables.** Counts and shares for school, sex, address, family size, parents' status and guardian, with bar charts.
6. **Grades.** Histograms and density curves for G1, G2 and G3, and a pass/fail split (pass means G3 of 10 or more).
7. **Correlation.** A correlation matrix of all numeric columns, and scatter plots of G1 and G2 against G3 with a fitted line.
8. **Group comparisons.** Cross-tabs and G3 averages by sex, address and school, then the effect of past failures and study time on G3.

## Main finding

**Past grades carry almost all of the signal, and the demographic gaps are small.** G3 correlates 0.905 with G2 and 0.801 with G1, against −0.360 for the number of past class failures, 0.217 for the mother's education and 0.152 for the father's.

The splits point the same way but are narrower. Boys average 10.91 on G3 against 9.97 for girls, urban students 10.67 against 9.51 for rural, and the GP school 10.49 against 9.85 for MS. 130 of the 395 students fail (32.9%), and the rate is higher for girls (36.1%) than boys (29.4%) and for rural students (37.5%) than urban (31.6%).

Past failures separate the grades more sharply than any of the categorical splits: mean G3 falls from 11.25 with no failures (n = 312) to 8.12 with one (n = 50), 6.24 with two (n = 17) and 5.69 with three (n = 16).

The sample is lopsided, which limits how far the group comparisons can be pushed: 88.4% of the students are at GP against 11.6% at MS, 77.7% urban against 22.3% rural, and 71.1% from families of more than three against 28.9%.

## Tools used

`Python`, `pandas`, `matplotlib`, `seaborn`

## How to run / reproduce

Download `student.zip` from UCI, extract `student-mat.csv` (the 395-student mathematics file), save it comma-separated as `student_data.csv` beside `analysis.ipynb`, then `pip install pandas matplotlib seaborn jupyter` and run the notebook.

## Contents

- analysis.ipynb — the analysis notebook (outputs cleared, no local paths).
- README.md — this file.
- `WhatsApp Image 2026-12-08 at 12.24.51 AM.jpeg` — the banner image above.

## Notes

- No raw datasets, exam papers, lecture material, or third-party work are included in this repository.
- Where a dataset is public, the source is named above so you can download it yourself.
- The figures above come from running `analysis.ipynb` on `student_data.csv`, built from `student-mat.csv` as described above; the notebook in the repository is stored with its outputs cleared.

---

Hamsa Hani Elassal · [github.com/Hamsa-Elasaal](https://github.com/Hamsa-Elasaal)
