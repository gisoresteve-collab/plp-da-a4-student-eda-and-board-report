## Board Summary

Duka Electronics generated KES 71.79 million in revenue from 1,000 transactions between 1 January and 29 June 2026. Nairobi was the leading branch, contributing KES 26.11 million (36.36%) of total revenue, while Eldoret contributed the least at KES 8.84 million (12.32%). Laptops were the largest product category, generating KES 41.54 million (57.85%); tablets added 26.95%. Together, these two products accounted for 84.80% of revenue, indicating product concentration. In-store sales contributed 57.07%, followed by online sales at 31.74% and phone orders at 11.20%. Monthly revenue peaked in April at KES 13.52 million before declining to KES 10.90 million in June. Branch trends varied, although Nairobi led monthly. For the second half of 2026, management should investigate the post-April revenue decline, examine the drivers of Nairobi's performance, assess opportunities across lower-revenue branches and channels, and monitor dependence on laptops and tablets. These findings describe a synthetic dataset, not verified company trading records.
## Student Performance EDA: Five Key Insights

1. **Learners at risk:** 99 students (8.25%) had an average score below 60, using our analytical performance cut-off.
2. **Study hours and performance:** Study hours had a strong positive correlation with average score (Pearson r = 0.7039). This is an association, not proof of causation.
3. **School-type difference:** Private school students averaged 76.13 in Mathematics, compared with 70.25 for public school students. The difference was statistically significant (p < 0.001).
4. **County variation:** Nakuru recorded the highest Mathematics pass rate (91.58%), while Nyeri recorded the lowest (83.74%).
5. **Attendance and performance:** Students in higher attendance groups generally recorded higher Mathematics scores.

### Recommendations

1. **Provide targeted academic support:** Identify learners with average scores below 60 and provide structured Mathematics support, supervised revision and regular progress assessments.

2. **Strengthen attendance and study habits:** Monitor attendance, follow up on persistent absenteeism and encourage consistent study routines. Evaluate progress through regular assessments.

### Limitations

The dataset is synthetic. Correlation does not establish causation, and the performance thresholds are analytical choices rather than official examination standards.

## How to Run the Notebooks

### Requirements
- Python 3
- Jupyter Notebook or JupyterLab
- pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy

### Setup

Open a terminal in the project folder and install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

Start JupyterLab:

```bash
jupyter lab
```

### Notebook execution order

1. Open `student_eda.ipynb` and run all cells from top to bottom.
2. Open `board_report.ipynb` and run all cells from top to bottom.

Ensure the required input datasets and project files are available in their expected folders before running the notebooks.

### Required Project Files

- `student_eda.ipynb` – Student performance analysis.
- `board_report.ipynb` – Duka Electronics board analysis.
- Input CSV datasets used by the notebooks.
- `figures/` – Generated student analysis charts.
- `reports/duka_board_report.png` – Duka board report image.
- Other supporting project files and outputs referenced by the notebooks.

## Duka Electronics Board Report

![Duka Electronics First-Half 2026 Board Report](reports/duka_board_report.png)