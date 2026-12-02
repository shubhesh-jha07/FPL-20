# FPL20: Pandas Filtering and Sorting

## Aim
To store student records in a Pandas DataFrame, filter eligible students and sort them.

## Eligibility Criteria
A student is eligible when:
- Marks are at least 60.
- Attendance is at least 75%.

## Sorting
Eligible students are sorted by:
1. Marks in descending order.
2. Name in alphabetical order when marks are tied.

## Concepts Used
- `pd.DataFrame()` creates the DataFrame.
- Boolean conditions filter eligible students.
- `sort_values()` sorts the eligible records.
- `len()` counts eligible students.

## How to Run
Install Pandas if required:
```bash
python -m pip install pandas
```

Run the program:
```bash
python fpl20.py
```

## Sample Test Cases
See `sample.txt` for three test cases covering eligible students, no eligible students and tied marks.
