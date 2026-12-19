# Practical 3 -- Statistical Distributions Using Python

## Overview

This practical uses Python to explore statistical distributions and
probability concepts with a transaction dataset. It includes data
cleaning, distribution fitting, probability calculations, and
visualizations.

## Dataset

The notebook reads the following Excel file:

`spread_locator_dataset.xlsx`

Place this file in the same folder as `PR3.ipynb` before running the
notebook. The dataset should contain these columns:

-   `transaction_date`
-   `transaction_amount`
-   `transaction_count`
-   `transaction_status`
-   `customer_id`

## Objectives

-   Load and inspect transaction data.
-   Clean missing values and convert columns to suitable data types.
-   Model transaction occurrence using the Bernoulli distribution.
-   Explore weekly transaction counts using the Binomial distribution.
-   Model daily transaction frequency using the Poisson distribution.
-   Fit Log-Normal and Pareto distributions to transaction amounts.
-   Check normality visually using a Q-Q plot.
-   Apply Box-Cox transformation and compare skewness.
-   Calculate a Z-score and estimate the probability of transactions
    above ₹5,000.
-   Plot the Probability Density Function (PDF) and Cumulative
    Distribution Function (CDF).

## Requirements

Install Python 3 and the following libraries:

``` bash
pip install numpy pandas matplotlib seaborn scipy openpyxl jupyter
```

`openpyxl` is required by Pandas to read Excel (`.xlsx`) files.

## How to Run

1.  Keep `PR3.ipynb` and `spread_locator_dataset.xlsx` in the same
    directory.

2.  Open a terminal or command prompt in that directory.

3.  Start Jupyter Notebook:

    ``` bash
    jupyter notebook
    ```

4.  Open `PR3.ipynb`.

5.  Run the cells from top to bottom.

## Practical Workflow and Code Blocks

### 1. Importing Libraries and Data Preprocessing

Imports NumPy, Pandas, Matplotlib, Seaborn, and statistical functions
from SciPy. Reads the Excel dataset, displays sample rows and dataset
information, checks missing values and summary statistics, converts date
and numeric columns, removes rows with missing required values, and
selects positive transaction amounts for distribution analysis.

### 2. Bernoulli Distribution -- Transaction Occurrence

Groups transaction counts by customer and week. Converts each
customer-week result into a binary outcome: `1` when a transaction
occurred and `0` otherwise. Calculates the observed probability of
occurrence and uses the Bernoulli PMF to plot the probabilities of the
two outcomes.

### 3. Binomial Distribution -- Weekly Transactions

Uses the customer-week transaction counts to determine the maximum count
(`n`) and calculate a probability parameter (`p`). It then evaluates the
Binomial PMF for values from zero to `n` and displays the probabilities
in a bar chart.

### 4. Poisson Distribution -- Daily Transactions

Groups records by transaction date and counts the transactions per day.
The average daily count is used as the Poisson rate parameter
(`lambda`). The Poisson PMF is calculated and plotted for a range of
daily transaction counts.

### 5. Log-Normal Distribution -- Transaction Amounts

Fits a Log-Normal distribution to positive transaction amounts using
SciPy. It calculates the fitted probability density and overlays the
fitted curve on a density-scaled histogram of the observed amounts.

### 6. Power Law / Pareto Distribution -- Transaction Amounts

Fits a Pareto distribution to positive transaction amounts. It
calculates the fitted density and compares the Pareto curve with the
observed transaction-amount histogram.

### 7. Q-Q Plot -- Normality Check

Creates a Quantile-Quantile (Q-Q) plot comparing the transaction amounts
with theoretical normal-distribution quantiles. Points close to the
reference line suggest a closer fit to normality; systematic deviations
indicate differences from a normal distribution.

### 8. Box-Cox Transformation

Applies the Box-Cox transformation to the positive transaction amounts.
It displays histograms before and after transformation and calculates
skewness for both datasets to show how the distribution shape changes.

### 9--10. Z-Score and Probability Above ₹5,000

Calculates the mean and standard deviation of transaction amounts, then
computes the Z-score for ₹5,000. It estimates the probability of an
amount exceeding ₹5,000 using the fitted normal model and compares this
estimate with the actual proportion in the dataset.

**Note:** Code cells 9 and 10 perform the same calculation and print
essentially the same results; cell 10 is a repeated version of cell 9.

### 11. Probability Density Function (PDF) and Cumulative Distribution Function (CDF)

Uses a normal model based on the transaction-amount mean and standard
deviation. Plots the PDF, which represents probability density, and the
CDF, which gives cumulative probability up to a value. It also prints
the model CDF probability at ₹5,000.

## Key Concepts

  -----------------------------------------------------------------------
  Concept                             Purpose in this practical
  ----------------------------------- -----------------------------------
  Bernoulli distribution              Models a binary outcome:
                                      transaction or no transaction.

  Binomial distribution               Models the number of successes in a
                                      fixed number of trials.

  Poisson distribution                Models event counts over a fixed
                                      interval, such as transactions per
                                      day.

  Log-Normal distribution             Models positive values whose
                                      logarithms follow a normal
                                      distribution.

  Pareto distribution                 Models a heavy-tailed pattern where
                                      large values are relatively
                                      uncommon.

  Q-Q plot                            Visually compares sample quantiles
                                      with theoretical distribution
                                      quantiles.

  Box-Cox transformation              Transforms positive data to help
                                      reduce skewness and improve
                                      normality.

  Z-score                             Expresses how many standard
                                      deviations a value is from the
                                      mean.

  PDF                                 Describes probability density
                                      across values of a continuous
                                      variable.

  CDF                                 Gives the probability that a
                                      variable is less than or equal to a
                                      specified value.
  -----------------------------------------------------------------------

## Important Notes

-   The notebook expects the Excel dataset to be named exactly
    `spread_locator_dataset.xlsx`.
-   The analysis uses positive transaction amounts for fitting
    distributions and applying the Box-Cox transformation.
-   The normal-model probability above ₹5,000 is an estimate based on a
    normal distribution; it may differ from the actual proportion in the
    dataset.
-   The Binomial block uses the maximum observed customer-week
    transaction count as `n` and calculates `p` as the mean count
    divided by `n`. This is the parameterization used in the notebook.
-   Distribution fitting and plots describe the supplied dataset;
    results may change if the dataset is replaced or updated.

## Conclusion

This practical demonstrates how statistical distributions and
probability functions can be applied to transaction data. It combines
data preprocessing, statistical modeling, probability estimation,
transformations, and graphical analysis using Python.
