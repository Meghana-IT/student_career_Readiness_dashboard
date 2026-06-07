# Data Cleaning Documentation

## Project Overview

Project Name: Student Career Readiness Dashboard

Objective:
The objective of this project was to prepare raw student career-related data for analytics and dashboard development. The raw datasets contained several data quality issues including duplicates, invalid values, missing values, formatting inconsistencies, and standardization problems.

All cleaned datasets were stored separately to preserve the original raw data.

---

# Files Processed

The following files were cleaned:

1. students.csv
2. skills.csv
3. projects.csv
4. certifications.csv
5. internships.csv
6. mock_interviews.csv

Cleaned versions were exported to:

02_Cleaned_Data/

---

# Data Cleaning Workflow

The cleaning process followed the sequence below:

Raw Data
→ Data Profiling
→ Duplicate Analysis
→ Invalid Data Detection
→ Missing Value Handling
→ Standardization
→ Validation
→ Export Clean Data

---

# Step 1: Data Profiling

Before making any modifications, each dataset was profiled to understand:

* Total records
* Total columns
* Data types
* Missing values
* Duplicate records
* Invalid values
* Unique categories
* Value distributions

Common commands used:

* info()
* describe()
* isnull().sum()
* value_counts()
* unique()

---

# Step 2: Duplicate Analysis

Duplicates were investigated before removal.

The following duplicate detection techniques were used.

## Exact Duplicate Records

Entire rows repeated.

Example:

Student_ID | Name
101 | Ravi
101 | Ravi

Detection:

duplicated()

Action:
Removed duplicate rows after validation.

---

## Single Column Duplicates

Duplicate values within one column.

Example:

Student_ID repeated multiple times.

Detection:

duplicated(subset=["Student_ID"])

Purpose:
Check uniqueness of primary key columns.

---

## Multiple Column Duplicates

Duplicate combinations across multiple columns.

Example:

Student_ID + Skill

Detection:

duplicated(subset=["Student_ID","Skill"])

Purpose:
Detect repeated student-skill assignments.

---

## Common Column Duplicate Analysis

Checked duplicate occurrences on business-critical columns.

Examples:

* Email
* Student_ID
* Project_ID
* Certification_ID

Purpose:
Identify key constraint violations.

---

## Sorted Duplicate Investigation

Records were sorted before inspection.

Example:

sort_values()

Purpose:
Make duplicate groups easier to investigate.

---

## Aggregated Duplicate Analysis

Duplicate counts calculated using:

groupby()
size()

Purpose:
Identify highly repeated records.

---

# Step 3: Invalid Data Detection

Each column was validated against business rules.

---

## Age Validation

Rule:

18 ≤ Age ≤ 60

Detection:

(Age < 18) OR (Age > 60)

Invalid values were flagged.

---

## Email Validation

Checks performed:

* Missing @ symbol
* Missing domain
* Improper format

Invalid emails were identified.

---

## Score Validation

Rule:

0 ≤ Score ≤ 100

Checked for:

* Negative values
* Values greater than 100

---

## Completion Percentage Validation

Rule:

0 ≤ Completion_Percent ≤ 100

Invalid percentages were identified.

---

## Degree Validation

Degree names were standardized.

Examples:

Btech → B.Tech
B.TECH → B.Tech
BSc → B.Sc
BCom → B.Com

---

## Career Path Validation

Allowed values reviewed.

Examples:

* Data Analyst
* Product Manager
* Software Engineer
* Data Scientist
* Business Analyst

Unexpected categories were investigated.

---

# Step 4: Missing Value Handling

All invalid values were first converted into missing values (NaN).

This ensured a consistent missing value treatment strategy.

Examples:

Invalid Email
→ NaN

Invalid Degree
→ NaN

Invalid Score
→ NaN

---

# Missing Value Strategies

Different strategies were used depending on the column.

## Student_Name

Missing names replaced using Student_ID.

Example:

Student_1001

Reason:
Preserve record identity.

---

## Degree

Missing values replaced using business rules and available category information.

---

## Score Columns

Missing scores handled using statistical review.

Approach depended on column context.

---

## Categorical Columns

Used:

* Mode
* Business category mapping
* Unknown category assignment

Where appropriate.

---

# Step 5: Data Standardization

Standardization performed to improve consistency.

Examples:

Btech
BTech
B.TECH

↓

B.Tech

---

Trailing and leading spaces removed.

Examples:

" SQL "
→ SQL

" Data Analyst "
→ Data Analyst

---

Case inconsistencies corrected.

Examples:

python
Python
PYTHON

↓

Python

---

# Step 6: Data Validation

After cleaning, validation checks were executed.

Verified:

* No unwanted duplicates
* No invalid ages
* No invalid scores
* No invalid completion percentages
* Standardized categories
* Consistent data types

Validation commands included:

isnull().sum()

duplicated().sum()

describe()

value_counts()

unique()

---

# Data Quality Issues Encountered

The following issues were identified during cleaning:

1. Exact duplicate rows
2. Duplicate primary keys
3. Duplicate business keys
4. Missing values
5. Invalid ages
6. Invalid scores
7. Invalid completion percentages
8. Invalid email addresses
9. Degree naming inconsistencies
10. Case sensitivity issues
11. Leading/trailing spaces
12. Category standardization issues
13. Out-of-range numeric values
14. Null values generated from invalid data
15. Data type inconsistencies

---

# Final Output

All cleaned datasets were exported into:

02_Cleaned_Data/

Files generated:

* students_clean.csv
* skills_clean.csv
* projects_clean.csv
* certifications_clean.csv
* internships_clean.csv
* mock_interviews_clean.csv

These datasets were approved for Power BI data modeling and dashboard development.

---

# Conclusion

The raw datasets underwent systematic profiling, auditing, validation, and cleaning before dashboard development. The process ensured improved data quality, consistency, reliability, and readiness for analytics and reporting.
