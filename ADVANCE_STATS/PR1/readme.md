# Probability and Statistics – Student Performance Analysis

## Project Overview
This project uses Python to apply probability and statistics concepts to a student performance dataset. It explores the relationship between study habits, attendance, group discussions, previous test scores, and final exam results.

## Dataset
The notebook reads the following CSV file:

`expectation_decider_dataset.csv`

Place the CSV file in the same folder as `PR1.ipynb` before running the notebook.

The notebook uses these dataset columns:
- `final_exam_pass` – whether the student passed or failed the final exam
- `study_hours` – study hours per week
- `attendance` – attendance percentage
- `group_discussion` – whether the student participated in group discussion
- `previous_test_score` – previous test score

## Tasks Performed

1. **Basic Probability**
   - Calculates the probability that a student passes the final exam.
   - Calculates the probability that a student studies more than 10 hours per week.
   - Calculates the probability that a student's attendance is greater than 80%.

2. **Theoretical and Empirical Probability**
   - Compares the theoretical probability of participating in a group discussion (0.5) with the empirical probability calculated from the dataset.
   - Calculates the difference between the two probabilities.

3. **Random Variable**
   - Calculates the probabilities of getting 0, 1, 2, or 3 passes in 3 trials using the pass and fail probabilities from the dataset.
   - Calculates the mean and variance of the random variable.

4. **Venn Diagram**
   - Defines event A as studying more than 10 hours per week.
   - Defines event B as having attendance greater than 80%.
   - Displays the number of students in only A, only B, both events, and neither event.
   - Calculates the probabilities of A, B, A and B, and A or B.

5. **Contingency Table**
   - Creates a table comparing group discussion participation with final exam results.

6. **Joint, Marginal, and Conditional Probability**
   - Calculates the joint probability of participating in group discussion and passing.
   - Calculates the marginal probability of passing.
   - Calculates the conditional probability of passing among students who participated in group discussion.

7. **Independence and Mutual Exclusivity Checks**
   - Compares the joint probability with the product of the corresponding marginal probabilities as an independence check.
   - Displays the joint probability for the group-discussion-and-pass events.

8. **Bayes' Theorem**
   - Uses the provided high-attendance and low-attendance probabilities to calculate the probability of passing given high attendance.

9. **Data Visualization and Summary**
   - Creates box plots for study hours, attendance, and previous test scores, grouped by final exam result.
   - Calculates the average of these three measures for students who passed and failed.

## Technologies and Libraries
- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Matplotlib-Venn

## Installation

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scipy matplotlib-venn notebook
```

## How to Run

1. Download or clone this project.
2. Keep `PR1.ipynb` and `expectation_decider_dataset.csv` in the same folder.
3. Install the required libraries.
4. Open a terminal in the project folder.
5. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Open `PR1.ipynb`.
7. Run the notebook cells from top to bottom.

## Project Files

```text
PR1/
│
├── PR1.ipynb
├── expectation_decider_dataset.csv
└── README.md
```

## Note
The notebook depends on `expectation_decider_dataset.csv`. The CSV file is not embedded in the notebook, so it must be available in the same directory when the notebook is executed.
