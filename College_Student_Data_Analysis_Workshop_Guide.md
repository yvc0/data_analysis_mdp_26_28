# College Student Data Analysis Workshop

## NumPy, Pandas and Matplotlib \| 2.5-Hour Hands-on Training

**Audience:** Intermediate students\
**Duration:** 150 minutes\
**Dataset:** `college_student_dataset_150.csv`\
**Notebook:** `College_Student_Data_Analysis_CSV_Workshop.ipynb`

------------------------------------------------------------------------

## 1. Workshop objective

The goal of this workshop is to teach students how to use Python to
analyze a realistic college dataset. Students will work as junior data
analysts supporting an academic and placement team.

By the end of the workshop, students should be able to:

1.  Load a CSV file using Pandas.
2.  Inspect rows, columns, data types and missing values.
3.  Clean missing or duplicate data.
4.  Use NumPy arrays and statistical functions.
5.  Filter, sort and group student records.
6.  Calculate academic and learning indicators.
7.  Create charts using Matplotlib.
8.  Explain findings in simple, evidence-based language.

**Important dataset note:** The 150 records are synthetic and created
for education. Names and scores do not represent real people. Do not use
this sample data to make decisions about actual students. The placement
category is a practice label, not a validated prediction.

------------------------------------------------------------------------

## 2. Files required

Keep these two files together in one folder:

-   `college_student_dataset_150.csv` --- student dataset.
-   `College_Student_Data_Analysis_CSV_Workshop.ipynb` --- runnable
    Jupyter Notebook.

### Open in Google Colab

1.  Visit https://colab.research.google.com/
2.  Choose **File → Upload notebook**.
3.  Upload the `.ipynb` notebook.
4.  Upload the CSV when the notebook prompts you, or use the Files panel
    to upload it.
5.  Run notebook cells one by one.

### Run locally

Install the libraries if needed:

``` bash
pip install numpy pandas matplotlib jupyter
```

Start Jupyter:

``` bash
jupyter notebook
```

Open the notebook and make sure the CSV is in the same working folder.

------------------------------------------------------------------------

## 3. Workshop timetable --- 150 minutes

  -----------------------------------------------------------------------
  Time                    Topic                   Practical work
  ----------------------- ----------------------- -----------------------
  0--10 min               Introduction and        Explain the college
                          dataset                 analyst scenario and
                                                  inspect the CSV

  10--30 min              NumPy                   Arrays, statistics,
                                                  masks and vectorized
                                                  operations

  30--75 min              Pandas                  Load, inspect, clean,
                                                  filter, sort, group and
                                                  summarize

  75--115 min             Matplotlib              Create and interpret
                                                  charts

  115--140 min            Mini-project            Team analysis and
                                                  recommendations

  140--150 min            Quiz and recap          Review important
                                                  concepts
  -----------------------------------------------------------------------

**Teaching method:** Ask a question → ask students to predict the result
→ run the code → inspect the output → explain the finding.

------------------------------------------------------------------------

# Part A --- Understand the dataset

## 4. Dataset columns

The CSV contains 150 fictional student records and these 16 columns:

  Column                     Meaning
  -------------------------- ---------------------------------------------------
  `Student_ID`               Unique student reference
  `Student_Name`             Fictional student name
  `Department`               CSE, ECE, IT, EEE or AIML
  `Year`                     Year of study (1--4)
  `Gender`                   Synthetic category for practicing group summaries
  `Attendance_Percent`       Attendance percentage
  `Study_Hours_Per_Week`     Weekly study hours
  `Python_Marks`             Python score out of 100
  `DBMS_Marks`               DBMS score out of 100
  `Statistics_Marks`         Statistics score out of 100
  `Communication_Score`      Communication assessment score
  `Aptitude_Score`           Aptitude assessment score
  `Coding_Problems_Solved`   Number of coding problems practiced
  `Projects_Completed`       Number of projects completed
  `Internship_Completed`     Internship completion status
  `Placement_Status`         Synthetic final-year preparation category

Some numeric columns intentionally contain missing values. Students will
use these to practice data cleaning.

------------------------------------------------------------------------

# Part B --- Introduction to Data Analysis

## 5. What is Data Analysis?

Data Analysis is the process of collecting, inspecting, cleaning,
transforming and analyzing data to discover useful information and
support decisions.

### Examples across industries

  Industry     Example
  ------------ ---------------------------------------------
  Education    Student performance and attendance analysis
  Healthcare   Patient visit and service analysis
  Banking      Transaction and spending analysis
  E-commerce   Product sales and customer behavior
  Sports       Player performance analysis
  Transport    Traffic and travel-time analysis
  Business     Revenue and customer analysis

## 6. The data analysis workflow

1.  **Ask a question:** What do we want to understand?
2.  **Collect data:** Obtain a CSV, database table or other source.
3.  **Inspect data:** Check rows, columns, data types and missing
    values.
4.  **Clean data:** Handle missing values, duplicates and invalid
    values.
5.  **Analyze data:** Calculate statistics, filter and group records.
6.  **Visualize data:** Create charts to communicate patterns.
7.  **Explain findings:** Summarize what the results show and their
    limitations.

## 7. Three Python libraries

  -----------------------------------------------------------------------
  Library                 Main purpose            Example use
  ----------------------- ----------------------- -----------------------
  NumPy                   Numerical calculations  Average, median and
                          and arrays              standard deviation

  Pandas                  Tabular data analysis   CSV loading, filtering
                                                  and grouping

  Matplotlib              Data visualization      Bar, line, histogram
                                                  and scatter charts
  -----------------------------------------------------------------------

Remember:

**NumPy calculates → Pandas organizes and analyzes → Matplotlib
communicates.**

------------------------------------------------------------------------

# Part C --- NumPy

## 8. Import NumPy

``` python
import numpy as np
```

NumPy is useful for efficient numerical calculations on arrays.

## 9. Create a NumPy array

``` python
import numpy as np

marks = np.array([78, 85, 92, 67, 88, 45, 56, 90])

print(marks)
print(type(marks))
print("Dimensions:", marks.ndim)
print("Shape:", marks.shape)
print("Number of values:", marks.size)
```

### Important concepts

-   `np.array()` creates an array.
-   `ndim` gives the number of dimensions.
-   `shape` gives the size along each dimension.
-   `size` gives the total number of elements.

## 10. Indexing and slicing

``` python
marks = np.array([78, 85, 92, 67, 88, 45, 56, 90])

print("First mark:", marks[0])
print("Third mark:", marks[2])
print("First three:", marks[:3])
print("Last two:", marks[-2:])
```

Python indexing starts at zero.

## 11. Statistical functions

``` python
marks = np.array([78, 85, 92, 67, 88, 45, 56, 90])

print("Mean:", np.mean(marks))
print("Median:", np.median(marks))
print("Maximum:", np.max(marks))
print("Minimum:", np.min(marks))
print("Standard deviation:", np.std(marks))
print("25th percentile:", np.percentile(marks, 25))
print("75th percentile:", np.percentile(marks, 75))
```

### Meaning of the functions

  Function            Meaning
  ------------------- -----------------------------------------
  `np.mean()`         Arithmetic average
  `np.median()`       Middle value after sorting
  `np.max()`          Largest value
  `np.min()`          Smallest value
  `np.std()`          Standard deviation, a measure of spread
  `np.percentile()`   Value at a specified percentile

## 12. Boolean masking

Boolean masking selects values that meet a condition.

``` python
marks = np.array([78, 85, 92, 67, 88, 45, 56, 90])

above_80 = marks[marks >= 80]
below_40 = marks[marks < 40]

print("Scores 80 or above:", above_80)
print("Scores below 40:", below_40)
print("Count scoring 80 or above:", np.sum(marks >= 80))
```

For multiple conditions, use `&` for AND and `|` for OR. Put each
condition in parentheses.

``` python
selected = marks[(marks >= 60) & (marks <= 85)]
print(selected)
```

## 13. Vectorized operations

NumPy can apply an operation to all array values without writing a loop.

``` python
scores = np.array([42, 68, 83, 97, 100])

# Add five practice bonus marks, but cap every score at 100.
bonus_scores = np.minimum(scores + 5, 100)

print("Before:", scores)
print("After:", bonus_scores)
```

## 14. NumPy practice questions

1.  Count students scoring above 75.
2.  Find the median of the Statistics marks.
3.  Display Python scores from 60 to 80 inclusive.
4.  Explain standard deviation in one sentence.
5.  Add five marks to an array, without allowing any score to exceed
    100.

------------------------------------------------------------------------

# Part D --- Pandas

## 15. Import Pandas and load a CSV file

``` python
import pandas as pd

df = pd.read_csv("college_student_dataset_150.csv")

print(df.head())
```

`read_csv()` loads a CSV file into a Pandas DataFrame.

## 16. Inspect the dataset

``` python
print("Shape:", df.shape)
print("Rows:", df.shape[0])
print("Columns:", df.shape[1])

display(df.head())
display(df.tail())

df.info()
display(df.describe())
```

### Important inspection functions

  Function           Purpose
  ------------------ ----------------------------------------
  `head()`           Displays the first rows
  `tail()`           Displays the last rows
  `shape`            Returns rows and columns
  `columns`          Lists column names
  `dtypes`           Shows data types
  `info()`           Shows structure and non-null counts
  `describe()`       Statistical summary of numeric columns
  `isnull().sum()`   Counts missing values by column

## 17. Check missing values

``` python
missing = df.isnull().sum()
print(missing)
```

Missing values can affect calculations and analysis. First inspect how
much data is missing and why, then choose an appropriate handling
method.

## 18. Clean missing values

``` python
clean = df.copy()

numeric_columns = clean.select_dtypes(include="number").columns

for column in numeric_columns:
    clean[column] = clean[column].fillna(clean[column].median())

print(clean.isnull().sum())
```

Important functions:

-   `copy()` creates a separate working copy.
-   `select_dtypes()` selects columns by data type.
-   `fillna()` replaces missing values.
-   `median()` calculates the median.

**Teaching point:** Median is less affected by extreme values than the
mean. In real projects, the correct strategy depends on the reason data
is missing.

## 19. Check duplicates

``` python
print("Duplicate student IDs:", clean["Student_ID"].duplicated().sum())
```

If duplicate IDs are confirmed and the data owner agrees that they are
duplicate records, they can be removed:

``` python
clean = clean.drop_duplicates(subset="Student_ID")
```

Do not automatically delete records without checking why they are
duplicated.

## 20. Select columns

``` python
print(clean["Student_Name"])

display(clean[["Student_Name", "Department", "Python_Marks"]])
```

-   One column: `df["Column_Name"]`
-   Multiple columns: `df[["Column1", "Column2"]]`

## 21. Filter records

### Students with attendance below 75%

``` python
low_attendance = clean[clean["Attendance_Percent"] < 75]

display(low_attendance[
    ["Student_Name", "Department", "Attendance_Percent"]
])
```

### Students scoring above 80 in Python

``` python
python_toppers = clean[clean["Python_Marks"] > 80]

display(python_toppers[
    ["Student_Name", "Department", "Python_Marks"]
])
```

### Multiple conditions

``` python
selected = clean[
    (clean["Attendance_Percent"] >= 75) &
    (clean["Python_Marks"] >= 80)
]

display(selected)
```

## 22. Sort records

``` python
# Highest Python marks first
display(clean.sort_values("Python_Marks", ascending=False).head(10))

# Lowest attendance first
display(clean.sort_values("Attendance_Percent").head(10))
```

## 23. Create a calculated column

``` python
subjects = [
    "Python_Marks",
    "DBMS_Marks",
    "Statistics_Marks"
]

clean["Academic_Average"] = clean[subjects].mean(axis=1)

display(clean[
    ["Student_Name", "Python_Marks", "DBMS_Marks",
     "Statistics_Marks", "Academic_Average"]
].head())
```

`axis=1` means calculate across columns for each row.

## 24. Create performance categories

``` python
import numpy as np

clean["Academic_Category"] = np.select(
    [
        clean["Academic_Average"] >= 75,
        clean["Academic_Average"] >= 60
    ],
    [
        "Good",
        "Average"
    ],
    default="Needs Support"
)

display(clean[["Student_Name", "Academic_Average", "Academic_Category"]])
```

These are illustrative classroom thresholds, not official academic
rules.

## 25. GroupBy analysis

Department-wise average Python marks:

``` python
department_average = clean.groupby("Department")["Python_Marks"].mean()

print(department_average)
```

Multiple summary calculations:

``` python
department_report = clean.groupby("Department").agg(
    Student_Count=("Student_ID", "count"),
    Average_Attendance=("Attendance_Percent", "mean"),
    Average_Python=("Python_Marks", "mean"),
    Average_DBMS=("DBMS_Marks", "mean"),
    Average_Statistics=("Statistics_Marks", "mean"),
    Average_Academic=("Academic_Average", "mean")
).round(2)

display(department_report)
```

### Useful GroupBy functions

-   `groupby()` --- groups records.
-   `mean()` --- average.
-   `sum()` --- total.
-   `count()` --- non-missing values count.
-   `min()` --- minimum.
-   `max()` --- maximum.
-   `agg()` --- multiple summary operations.

## 26. Year-wise performance

``` python
year_report = clean.groupby("Year").agg(
    Student_Count=("Student_ID", "count"),
    Average_Academic=("Academic_Average", "mean"),
    Average_Attendance=("Attendance_Percent", "mean"),
    Average_Aptitude=("Aptitude_Score", "mean")
).round(2)

display(year_report)
```

## 27. Subject-wise performance

``` python
subjects = ["Python_Marks", "DBMS_Marks", "Statistics_Marks"]

subject_average = clean[subjects].mean().sort_values()

display(subject_average)
print("Lowest average subject:", subject_average.idxmin())
print("Highest average subject:", subject_average.idxmax())
```

## 28. Study habit analysis

``` python
clean["Study_Hours_Group"] = pd.cut(
    clean["Study_Hours_Per_Week"],
    bins=[0, 5, 10, 15, 30],
    labels=["1–5 hours", "6–10 hours", "11–15 hours", "16+ hours"],
    include_lowest=True
)

study_report = clean.groupby("Study_Hours_Group", observed=False).agg(
    Students=("Student_ID", "count"),
    Average_Academic=("Academic_Average", "mean"),
    Average_Aptitude=("Aptitude_Score", "mean")
).round(2)

display(study_report)
```

## 29. Coding and project analysis

``` python
skills_report = clean.groupby("Department").agg(
    Average_Coding_Problems=("Coding_Problems_Solved", "mean"),
    Average_Projects=("Projects_Completed", "mean"),
    Average_Python_Marks=("Python_Marks", "mean")
).round(2)

display(skills_report)
```

## 30. Internship analysis

``` python
internship_report = pd.crosstab(
    clean["Year"],
    clean["Internship_Completed"],
    margins=True
)

display(internship_report)
```

## 31. Final-year placement preparation

``` python
final_year = clean[clean["Year"] == 4]

placement_report = final_year.groupby("Placement_Status").agg(
    Student_Count=("Student_ID", "count"),
    Average_Aptitude=("Aptitude_Score", "mean"),
    Average_Communication=("Communication_Score", "mean"),
    Average_Python=("Python_Marks", "mean"),
    Average_Projects=("Projects_Completed", "mean")
).round(2)

display(placement_report)
```

**Important:** Placement status is synthetic and illustrative. It is not
a validated employability model and must not be used to rank, reject or
make decisions about real students.

------------------------------------------------------------------------

# Part E --- Matplotlib

## 32. Introduction

Matplotlib is a Python library used to create charts and graphs.

Import it:

``` python
import matplotlib.pyplot as plt
```

Important chart elements:

-   `figure()` --- creates a figure.
-   `plot()` --- creates a line chart.
-   `bar()` --- creates a bar chart.
-   `barh()` --- creates a horizontal bar chart.
-   `hist()` --- creates a histogram.
-   `scatter()` --- creates a scatter plot.
-   `pie()` --- creates a pie chart.
-   `title()` --- adds a chart title.
-   `xlabel()` --- labels the x-axis.
-   `ylabel()` --- labels the y-axis.
-   `legend()` --- displays a legend.
-   `grid()` --- adds a grid.
-   `show()` --- displays the chart.
-   `savefig()` --- saves the chart to a file.

## 33. Chart 1 --- Department-wise academic average

**Question:** Which department has the highest average academic marks?

``` python
department_average = clean.groupby("Department")["Academic_Average"].mean()

plt.figure(figsize=(8, 5))
plt.bar(department_average.index, department_average.values)

plt.title("Department-wise Average Academic Marks")
plt.xlabel("Department")
plt.ylabel("Average marks")
plt.ylim(0, 100)
plt.grid(axis="y", alpha=0.25)

plt.tight_layout()
plt.show()
```

## 34. Chart 2 --- Subject-wise average

**Question:** Which subject has the lowest class average?

``` python
subjects = ["Python_Marks", "DBMS_Marks", "Statistics_Marks"]
subject_average = clean[subjects].mean()

plt.figure(figsize=(8, 5))
plt.bar(["Python", "DBMS", "Statistics"], subject_average.values)

plt.title("Average Marks by Subject")
plt.xlabel("Subject")
plt.ylabel("Average marks")
plt.ylim(0, 100)

plt.tight_layout()
plt.show()
```

## 35. Chart 3 --- Histogram of academic marks

**Question:** How are student marks distributed?

``` python
plt.figure(figsize=(8, 5))

plt.hist(clean["Academic_Average"], bins=12, edgecolor="black")

plt.title("Distribution of Student Academic Averages")
plt.xlabel("Academic average")
plt.ylabel("Number of students")

plt.grid(axis="y", alpha=0.25)
plt.tight_layout()
plt.show()
```

A histogram shows how frequently values occur within ranges.

## 36. Chart 4 --- Attendance vs marks

**Question:** Does attendance appear related to academic performance?

``` python
plt.figure(figsize=(8, 5))

plt.scatter(
    clean["Attendance_Percent"],
    clean["Academic_Average"]
)

plt.title("Attendance vs Academic Average")
plt.xlabel("Attendance percentage")
plt.ylabel("Academic average")

plt.grid(alpha=0.25)
plt.tight_layout()
plt.show()

correlation = clean["Attendance_Percent"].corr(
    clean["Academic_Average"]
)

print("Correlation:", round(correlation, 3))
```

**Important:** Correlation describes association, not causation. This
graph cannot prove that attendance alone causes higher marks.

## 37. Chart 5 --- Study hours vs marks

**Question:** Do students who study more tend to have higher academic
averages in this sample?

``` python
plt.figure(figsize=(8, 5))

plt.scatter(
    clean["Study_Hours_Per_Week"],
    clean["Academic_Average"]
)

plt.title("Weekly Study Hours vs Academic Average")
plt.xlabel("Study hours per week")
plt.ylabel("Academic average")

plt.grid(alpha=0.25)
plt.tight_layout()
plt.show()
```

## 38. Chart 6 --- Internship completion pie chart

**Question:** What proportion of students have completed internships?

``` python
internship_counts = clean["Internship_Completed"].value_counts()

plt.figure(figsize=(6, 6))

plt.pie(
    internship_counts.values,
    labels=internship_counts.index,
    autopct="%1.1f%%",
    startangle=90
)

plt.title("Internship Completion in the Sample")
plt.tight_layout()
plt.show()
```

## 39. Chart 7 --- Coding practice by department

**Question:** Which department has the highest average coding practice?

``` python
coding_average = clean.groupby(
    "Department"
)["Coding_Problems_Solved"].mean().sort_values()

plt.figure(figsize=(8, 5))

plt.barh(coding_average.index, coding_average.values)

plt.title("Average Coding Problems Solved by Department")
plt.xlabel("Average problems solved")
plt.ylabel("Department")

plt.tight_layout()
plt.show()
```

## 40. Chart 8 --- Subject averages by year

**Question:** How do subject averages compare across years of study?

``` python
year_subject = clean.groupby("Year")[subjects].mean()

plt.figure(figsize=(8, 5))

for column in subjects:
    plt.plot(
        year_subject.index,
        year_subject[column],
        marker="o",
        label=column.replace("_Marks", "")
    )

plt.title("Subject-wise Average Marks Across Study Years")
plt.xlabel("Year of study")
plt.ylabel("Average marks")
plt.xticks([1, 2, 3, 4])
plt.legend()
plt.grid(alpha=0.25)

plt.tight_layout()
plt.show()
```

------------------------------------------------------------------------

# Part F --- Mini Project

## 41. Project: College Student Insights Report

### Scenario

The college academic coordinator wants a short report based on the
student dataset. Students should work in groups of two or three.

### Questions to answer

1.  How many student records are available?
2.  Which department has the highest academic average?
3.  Which subject has the lowest average?
4.  How many students have attendance below 75%?
5.  How many students have an academic average below 60?
6.  What is the average aptitude score among final-year students?
7.  How many final-year students have completed internships?
8.  Does study time appear related to academic average?
9.  Which department has the highest average coding practice?
10. Suggest two useful student-support activities based on the findings.

### Required deliverables

Each group should prepare:

-   At least five numerical findings.
-   At least two charts.
-   Three observations.
-   Two practical recommendations.
-   A short presentation of their analysis.

### Example report structure

  -----------------------------------------------------------------------
  Area                                Finding
  ----------------------------------- -----------------------------------
  Academic performance                State the department with the
                                      highest average

  Attendance                          State how many students are below
                                      the chosen threshold

  Subject performance                 Identify the lowest-average subject

  Learning habits                     Describe the study-hours pattern

  Placement preparation               Summarize final-year internship and
                                      aptitude information
  -----------------------------------------------------------------------

Students should calculate the actual findings from the CSV rather than
copy example numbers.

------------------------------------------------------------------------

# Part G --- Student Practice Challenges

## 42. Challenge A --- Attendance monitoring

1.  Find students with attendance below 75%.
2.  Count low-attendance students by department.
3.  Create a bar chart of those counts.
4.  Display the five students with the lowest attendance.

## 43. Challenge B --- Subject improvement

1.  Find each student's lowest-scoring subject.
2.  Count students with Python marks below 50.
3.  Compare DBMS averages across departments.
4.  Create a subject-wise average chart.

## 44. Challenge C --- Placement preparation

1.  Filter final-year students.
2.  Find average aptitude scores by department.
3.  Compare internship completion across Year 3 and Year 4.
4.  Compare coding practice and project counts.
5.  Create one chart explaining a finding.

## 45. Challenge D --- Export analysis results

``` python
# Export cleaned student records.
clean.to_csv("cleaned_college_student_analysis.csv", index=False)

# Save a chart as an image.
plt.figure(figsize=(8, 5))

department_average = clean.groupby("Department")["Academic_Average"].mean()
plt.bar(department_average.index, department_average.values)

plt.title("Department Academic Average")
plt.xlabel("Department")
plt.ylabel("Average marks")

plt.tight_layout()
plt.savefig(
    "department_academic_average.png",
    dpi=150,
    bbox_inches="tight"
)

plt.show()
```

The output files are:

-   `cleaned_college_student_analysis.csv`
-   `department_academic_average.png`

------------------------------------------------------------------------

# Part H --- Important Points for Students

## 46. Common mistakes to avoid

1.  Forgetting to import a library before using it.
2.  Using the wrong CSV filename or folder path.
3.  Misspelling column names.
4.  Ignoring missing values before calculations.
5.  Using `=` instead of `==` in a comparison.
6.  Forgetting parentheses around conditions combined with `&` or `|`.
7.  Confusing `axis=0` and `axis=1`.
8.  Creating charts without titles or axis labels.
9.  Treating correlation as proof of causation.
10. Presenting synthetic data as real-world evidence.

## 47. Useful Pandas reference

  Requirement           Function or expression
  --------------------- ----------------------------
  Load CSV              `pd.read_csv()`
  Save CSV              `df.to_csv()`
  First records         `df.head()`
  Last records          `df.tail()`
  Rows and columns      `df.shape`
  Column information    `df.info()`
  Statistical summary   `df.describe()`
  Missing values        `df.isnull().sum()`
  Fill missing values   `df.fillna()`
  Remove duplicates     `df.drop_duplicates()`
  Select column         `df["column"]`
  Filter records        `df[df["column"] > value]`
  Sort records          `df.sort_values()`
  Group records         `df.groupby()`
  Multiple summaries    `df.agg()`
  Count categories      `df.value_counts()`
  Cross-tabulation      `pd.crosstab()`
  Create bins           `pd.cut()`

## 48. Useful NumPy reference

  Requirement                 Function
  --------------------------- ---------------------
  Create array                `np.array()`
  Mean                        `np.mean()`
  Median                      `np.median()`
  Maximum                     `np.max()`
  Minimum                     `np.min()`
  Standard deviation          `np.std()`
  Percentile                  `np.percentile()`
  Count true conditions       `np.sum(condition)`
  Conditional selection       `np.where()`
  Cap values at a maximum     `np.minimum()`
  Ignore NaN values in mean   `np.nanmean()`

## 49. Useful Matplotlib reference

  Requirement      Function
  ---------------- -----------------
  Create figure    `plt.figure()`
  Line chart       `plt.plot()`
  Bar chart        `plt.bar()`
  Horizontal bar   `plt.barh()`
  Histogram        `plt.hist()`
  Scatter plot     `plt.scatter()`
  Pie chart        `plt.pie()`
  Chart title      `plt.title()`
  X-axis label     `plt.xlabel()`
  Y-axis label     `plt.ylabel()`
  Legend           `plt.legend()`
  Grid             `plt.grid()`
  Display chart    `plt.show()`
  Save chart       `plt.savefig()`

------------------------------------------------------------------------

# Part I --- Quick Quiz

## 50. Questions

1.  What is the difference between a NumPy array and a Pandas DataFrame?
2.  What does `df.shape` return?
3.  What information does `df.info()` provide?
4.  Why might median be used to fill missing numeric values?
5.  What does `groupby()` do?
6.  Which chart is useful for displaying a distribution?
7.  Which chart is useful for exploring a relationship between two
    numeric variables?
8.  Does correlation prove causation?
9.  What is the purpose of `plt.savefig()`?
10. Why should synthetic workshop data not be used to judge actual
    students?

## 51. Suggested answers

1.  NumPy arrays are efficient numerical structures; DataFrames are
    labelled tables with rows and columns.
2.  A tuple containing the number of rows and columns.
3.  Column names, data types and non-null counts.
4.  Median is less sensitive to extreme values than the mean.
5.  It groups rows by category so summary calculations can be performed.
6.  Histogram.
7.  Scatter plot.
8.  No. Correlation indicates association, not causation.
9.  It saves a chart to an image file.
10. The records are fictional and do not represent actual student
    circumstances.

------------------------------------------------------------------------

# Part J --- Instructor Guidance

## 52. How to keep students engaged

Avoid teaching all functions as a lecture. Use practical questions
throughout the session.

Suggested questions:

-   Can we identify the top 10 performers?
-   Which department has the highest average?
-   How many students have low attendance?
-   Does study time appear related to marks?
-   Which subject has the lowest average?
-   How many students have completed internships?
-   What chart would best communicate this finding?

After each question, ask students to write the code and predict the
output before running it.

## 53. Suggested teaching sequence

1.  Introduce the college data analyst scenario.
2.  Open the CSV file and show its rows and columns.
3.  Explain NumPy with marks and numerical calculations.
4.  Load and inspect the CSV using Pandas.
5.  Demonstrate missing-value handling.
6.  Perform academic and department-wise analysis.
7.  Explore study habits, coding and internship data.
8.  Create charts using Matplotlib.
9.  Assign the group mini-project.
10. Ask students to present their findings.

## 54. Final takeaway

The purpose of this workshop is not simply to memorize library
functions. Students should understand how Python can turn a CSV file
into useful information.

**Question → CSV Data → Cleaning → Analysis → Visualization → Insights**

-   NumPy performs numerical calculations.
-   Pandas manages and analyzes tabular data.
-   Matplotlib visualizes results.

By the end of the workshop, students should be able to take a dataset,
investigate a practical question, produce meaningful charts and
communicate what they have discovered.
