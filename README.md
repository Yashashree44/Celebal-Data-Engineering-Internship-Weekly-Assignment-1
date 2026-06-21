
# Celebal Technologies - Data Engineering Internship
Week 1 Assignment: Basic Data Exploration and Cleaning using Pandas


## Final Summary
In this assignment, I used Python and the Pandas library to perform basic data exploration and data cleaning on a CSV dataset.

## Work Completed
- Loaded the dataset into a Pandas DataFrame using `pd.read_csv()`
- Explored the structure of the dataset using `head()`, `shape`, `columns`, and `dtypes`
- Identified missing values using `isnull().sum()`
- Handled missing values by filling or removing them based on data relevance
- Selected specific columns and filtered rows to perform basic data operations
- Removed duplicate rows to improve data quality
- Created a derived column `total_amount` using the formula:

  `total_amount = price * quantity`

- Saved the cleaned dataset as a new CSV file for further analysis

## Outcome
This task helped in understanding the complete basic workflow of data preprocessing using Pandas, including loading, inspecting, cleaning, transforming, and exporting data in a structured format.

## Additional Observations
- Data cleaning is an important step before analysis because missing values, duplicate rows, and inconsistent data can affect the accuracy of results.
- Creating a derived column such as `total_amount` helps convert raw transactional data into more meaningful business insights.
- Basic filtering and column selection make it easier to focus on relevant records for analysis.
- Saving the cleaned dataset separately ensures that the original raw dataset remains unchanged.
- This workflow can be extended further for reporting, visualization, and dashboard preparation.

## Key Learnings
Through this assignment, I learned how to:
- Work with CSV files using Pandas
- Inspect the structure and quality of a dataset
- Handle missing and duplicate values
- Perform basic filtering and column selection
- Create calculated fields for analysis
- Save cleaned data for downstream use

## Files Included
- `data_cleaning_assignment.ipynb`
- `cleaned_dataset.csv`
- `README.md`

## Submitted By
Your Name Yashashree jena
