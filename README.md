# Titanic Data Cleaning and Preprocessing

## Project Overview
This project focuses on cleaning and preprocessing the Titanic dataset using Python and Pandas. The goal was to identify and handle missing values, check for duplicate records, examine data types, rename columns, and prepare a clean dataset for further analysis.

## Dataset
The dataset was obtained from the [Kaggle Titanic Competition](https://www.kaggle.com/competitions/titanic/data).

It contains 891 passenger records and 12 original columns, including passenger information such as age, sex, passenger class, ticket fare, and survival status.

## Tools Used
- Python
- Google Colab
- Pandas

## Data Cleaning Process

The following steps were performed:

1. Loaded the Titanic CSV dataset into Google Colab using Pandas.
2. Inspected the dataset structure, dimensions, data types, and missing values.
3. Checked for duplicate records. No duplicate rows were found.
4. Filled the 177 missing Age values using the median age of 28.
5. Filled the 2 missing Embarked values using the mode, which was S.
6. Removed the Cabin column because 687 values were missing.
7. Converted the Pclass, Sex, and Embarked columns to categorical data types.
8. Renamed all column names to lowercase.
9. Validated the cleaned dataset and saved it as a CSV file.

## Project Results

- Original dataset: 891 rows and 12 columns.
- Cleaned dataset: 891 rows and 11 columns.
- Missing values after cleaning: 0.
- Duplicate rows: 0.
- All selected categorical columns were converted to the category data type.

## Project Files
- `titanic_cleaned.csv` – The cleaned Titanic dataset.
- `Synent_Task1_Titanic_Data_Cleaning.ipynb` – The Google Colab notebook containing the Python code and cleaning process.

## Conclusion
The Titanic dataset was successfully cleaned and prepared for further analysis. This project provided practical experience in using Python and Pandas for data cleaning and preprocessing.
