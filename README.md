TXON_01 — Data Cleaning & Basic Visualization
Intern: Buddha Ravi Teja
Internship: TXON Data Science Internship (1–30 December 2026)
Task 1: Data Cleaning & Basic Visualization with Pandas and Seaborn
Objective
Clean a real CSV dataset and show the cleaned data with basic charts. The goal is to find missing values, check duplicates, understand the data with basic statistics, fix the problems without dropping rows, and save a clean file for the next tasks.
Dataset
Pima Indians Diabetes dataset — 768 patients, 9 columns.
Column
Meaning
Pregnancies
Number of pregnancies
Glucose
Plasma glucose concentration
BloodPressure
Diastolic blood pressure
SkinThickness
Triceps skin fold thickness
Insulin
Serum insulin
BMI
Body mass index
DiabetesPedigreeFunction
Diabetes pedigree function
Age
Age in years
Outcome
Target — 1 = diabetic, 0 = not diabetic
Outcome count: 500 not diabetic (65.1%) and 268 diabetic (34.9%).
Files in this repository
File
What it is
diabetes-with-header.csv
Original dataset, before cleaning
TXON_01_data_cleaning_visualization.ipynb
Jupyter notebook with the full cleaning process, step by step
diabetes-cleaned.csv
Final file saved after cleaning
README.md
This file
Cleaning process
Load — Read the CSV into a Pandas DataFrame. Shape: (768, 9).
Understand the data — Check column names, data types and the first rows.
Find missing values — isnull() showed 0 empty cells. The real missing values were hiding as 0, which is impossible for a living person in Glucose, BloodPressure, SkinThickness, Insulin and BMI.
Check duplicates — 0 duplicate rows, so no patient is counted twice.
Basic statistics — df.describe() showed the damage before fixing it. Example: Insulin ranged from 0 to 846.
Clean — Replaced the fake 0 values with missing (NaN), then filled each column with its own median. Median was used instead of mean because a few very large values pull the mean up. Dropping rows was not done, because Insulin alone had 374 fake zeros — dropping them would throw away almost half the data.
Visualize — Made three basic charts (details below).
Save — Saved the cleaned data as diabetes-cleaned.csv.
Results
Hidden missing values found (fake zeros):
Column
Fake zeros
Median used to fill
Glucose
5
117
BloodPressure
35
72
SkinThickness
227
29
Insulin
374
125
BMI
11
32.3
Shape before cleaning: (768, 9)
Shape after cleaning: (768, 9) — no rows dropped
Empty cells: 0
Duplicate rows: 0
Missing values after median fill: 0
Charts
Pie chart — Outcome share: 500 not diabetic (65.1%) vs 268 diabetic (34.9%).
Histogram — Glucose distribution after cleaning.
Bar chart — Mean Glucose by Outcome.
Key insight
Diabetic patients have clearly higher Glucose and BMI on average:
Mean Glucose: 142.1 (diabetic) vs 110.7 (not diabetic)
Mean BMI: 35.4 (diabetic) vs 30.9 (not diabetic)
This is the main story of the data, and it is why Glucose and BMI will be important features in the later modelling task.
Tools used
Python 3.14.10 (py314)
Pandas
NumPy
Seaborn
Matplotlib
Jupyter Notebook
How to run
Keep the notebook and diabetes-with-header.csv in the same folder.
If the CSV is in the same folder as the notebook, load it with:
   df = pd.read_csv('diabetes-with-header.csv')
Run the notebook cells in order, from Step 0 to Step 6.
The notebook saves the cleaned file as diabetes-cleaned.csv.
