# Health Records Statistical Analysis

## Project Overview
This project performs statistical analysis on a synthetic health records dataset using Python. It examines patient demographics, health measurements, diabetes status, smoking status, and exercise frequency.

## Dataset
The notebook loads the following CSV file:

`health_records_synthetic.csv`

Keep this CSV file in the same folder as `PR2.ipynb` before running the notebook.

The notebook uses columns including:
- `visit_date`
- `age`
- `weight`
- `diabetes`
- `glucose_level`
- `smoking_status`
- `exercise_frequency`
- `bmi`

## Tasks Performed

### 1. Data Loading and Exploration
- Imports the required Python libraries.
- Loads the health records CSV file into a Pandas DataFrame.
- Converts `visit_date` into a datetime format.
- Displays column names and missing-value counts.
- Generates descriptive statistical summaries.

### 2. Confidence Intervals
- Calculates the mean age and its 95% confidence interval.
- Calculates the mean weight and its 95% confidence interval.
- Uses the t-distribution and standard error for the confidence intervals.

### 3. One-Sample T-Test
- Performs a one-sample t-test to compare the sample mean age with a hypothesized population mean of 45.
- Calculates the t-statistic, critical value, and p-value.
- Uses a 0.05 significance level to decide whether to reject the null hypothesis.

### 4. Independent Two-Sample T-Test
- Separates glucose-level values for patients with diabetes and patients without diabetes.
- Compares the average glucose levels of the two groups.
- Performs an independent two-sample t-test without assuming equal variances.
- Uses the p-value to make a statistical decision at the 0.05 significance level.

### 5. Chi-Square Test of Independence
- Creates a contingency table between smoking status and diabetes.
- Performs a chi-square test of independence.
- Displays the chi-square statistic and p-value.
- Checks whether smoking status and diabetes are statistically associated.

### 6. One-Way ANOVA
- Groups patients by exercise frequency: Daily, Weekly, Rarely, and Never.
- Compares the average BMI across these four groups.
- Performs a one-way ANOVA test.
- Uses the p-value to determine whether there is a statistically significant difference between group means.

### 7. Covariance and Correlation
- Calculates covariance between age and weight.
- Calculates the correlation between age and weight.
- Identifies whether the relationship is positive, negative, or has no linear correlation.

### 8. Data Visualization
- Creates a bar chart showing diabetes counts across smoking-status categories.
- Adds a chart title and axis labels for readability.

## Technologies and Libraries
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- SciPy

## Installation

Install the required libraries:

```bash
pip install pandas numpy matplotlib scipy notebook
```

## How to Run

1. Keep `PR2.ipynb` and `health_records_synthetic.csv` in the same folder.
2. Install the required libraries.
3. Open a terminal or command prompt in the project folder.
4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `PR2.ipynb`.
6. Run all cells from top to bottom.

## Project Structure

```text
project-folder/
│
├── PR2.ipynb
├── health_records_synthetic.csv
└── README.md
```

## Note
The notebook requires `health_records_synthetic.csv` to run. The dataset is loaded from a local CSV file and is not embedded in the notebook.
