# Final_4SF25CI050_3A

US Road Accident Analysis Using PySpark

Assignment Tasks and Implementation

1: Dataset Acquisition

Selected the US Accidents dataset containing real-world road accident information from 2016 to 2023.

The dataset includes accident severity, location, weather conditions, road conditions, and accident timestamps.

The CSV dataset was obtained from Hugging Face.

2: Dataset Upload and Environment Setup

Configured the PySpark environment using Databricks.

Uploaded the downloaded CSV dataset into Databricks so that Spark could access and process it.

3: Dataset Understanding and Initial Analysis

Loaded the CSV dataset into a PySpark DataFrame and performed initial analysis.

The following operations were performed:

- Displayed the dataset name and source URL.
- Checked the original file size.
- Read the CSV file into a DataFrame.
- Printed all column names.
- Counted the total number of records.
- Displayed the DataFrame schema.
- Counted the total number of columns.
- Displayed sample records.
- Identified important columns and their purposes.

4: Reading CSV with Appropriate Options

Read the CSV file using appropriate PySpark options.

Configured options such as:

- Header = True
- Infer Schema = True (for initial exploration)
- Appropriate delimiter
- Handling of missing values
- Parsing mode = PERMISSIVE

These options help Spark correctly interpret the CSV data and handle records that cannot be parsed properly.

5: Corrupted Record Detection

Checked the dataset for malformed or corrupted records using Spark's PERMISSIVE parsing mode.

Configured a separate column to capture corrupted records and filtered the DataFrame to identify them.

This helps identify records that do not follow the expected CSV structure.

If no corrupted records are found, this observation is documented in the project.

6: Schema Validation and Creation

Examined the inferred schema to verify whether the columns had appropriate data types.

Important columns such as accident ID, severity, timestamps, temperature, and other numerical attributes were checked.

Where necessary, a custom schema was created using StructType and StructField.

This ensures that the dataset uses suitable data types for further analysis.

7: Data Exploration and Quality Checks

Performed data quality analysis to understand the condition of the original dataset.

The following checks were performed:

- Identified null values in different columns.
- Checked duplicate records.
- Identified inconsistent and invalid values.
- Examined unexpected values.
- Performed statistical analysis using describe() and summary().

These checks help understand the quality of the dataset before applying transformations.

8: Data Transformations

Applied meaningful PySpark DataFrame transformations based on the road accident dataset.

The transformations include:

1. Column Renaming: Renamed selected columns to improve readability.
2. Filtering: Filtered accident records based on relevant conditions.
3. Adding Columns: Created new columns using withColumn().
4. Column Casting: Converted columns into appropriate data types.
5. Conditional Logic: Used when() and otherwise() to categorize accident records.
6. Date Transformation: Extracted year, month, and day from accident timestamps.
7. String Transformation: Applied string functions to clean and standardize text columns.
8. Aggregation: Used groupBy(), count(), avg(), and other functions to summarize accident data.
9. Sorting: Sorted accident records based on relevant attributes.

These transformations help improve data quality and make the dataset suitable for analysis.

Note: The final README should list only the transformations actually implemented in the notebook.

9: Null Value Handling

Identified and counted missing values in the dataset.

Applied suitable null-handling techniques based on the importance and data type of each column.

Methods such as fillna(), dropna(), and conditional replacement were considered.

The objective was to handle missing values without unnecessarily removing useful accident records.

10: Duplicate Removal

Checked the dataset for duplicate records.

Used dropDuplicates() or distinct() where appropriate to remove duplicate entries.

Compared the record count before and after duplicate removal to verify the result.

11: Final Data Validation

After cleaning and transformation, performed final validation.

The following checks were completed:

- Displayed the final DataFrame schema.
- Counted the final number of records.
- Counted the final number of columns.
- Verified null values.
- Verified duplicate records.
- Displayed sample records.
- Compared original and final dataset statistics.

This ensures that the processed dataset is consistent and ready for storage.

12: Writing Processed Data to Parquet

Saved the final transformed DataFrame in Parquet format using df.write.

Selected an appropriate write mode and output directory.

Read the saved Parquet data back into a new DataFrame to verify:

- Successful file creation.
- Schema consistency.
- Record count.
- Data availability.

