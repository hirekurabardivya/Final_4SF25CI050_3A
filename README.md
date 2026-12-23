# Final_4SF25CI050_3A

# US Road Accident Analysis Using PySpark

## Problem Statement

Process and analyze a large real-world US traffic accident dataset using Apache Spark (PySpark). This project focuses on understanding the dataset, identifying data quality issues, handling missing and duplicate records, applying data cleaning and transformation techniques, performing meaningful analysis, and storing the processed data in Parquet format.

## Dataset Details

- **Dataset Name:** US Accidents (2016–2023)
- **File Name:** `US_Accidents_March23.csv`
- **Source:** [Hugging Face Dataset](https://huggingface.co/datasets/ch1khang/us-accidents-2016-2023)
- **Direct CSV Download:** [Download Dataset](https://huggingface.co/datasets/ch1khang/us-accidents-2016-2023/resolve/main/US_Accidents_March23.csv?download=true)
- **Reported Dataset Size:** Approximately 3.06 GB
- **Reported Records:** 7,728,394
- **Coverage:** 49 US states
- **Time Period:** February 2016 – March 2023

The actual number of columns and records is verified by reading the downloaded CSV file.

## Technologies Used

- Python
- Apache Spark
- PySpark
- Databricks
- Google Colab
- Pandas (for optional result inspection)
- CSV
- Parquet

## Project Workflow

### 1. Dataset Loading
- Load the US accident dataset.
- Read the CSV file using PySpark.
- Inspect the dataset structure and column names.
- Display sample records.

### 2. Data Understanding
- Check the number of rows and columns.
- Examine the dataset schema.
- Understand column data types.
- Identify missing values.
- Calculate descriptive statistics.

### 3. Data Cleaning
- Handle missing values.
- Remove duplicate records.
- Correct inconsistent data.
- Clean unnecessary spaces in text columns.
- Convert columns into appropriate data types.
- Handle invalid timestamps and numeric values.

### 4. Data Transformation
- Extract year, month, date and hour from accident timestamps.
- Calculate accident duration.
- Create severity labels.
- Normalize categorical columns.
- Add useful derived columns for analysis.

### 5. Data Quality Validation
- Check null values.
- Identify duplicate accident IDs.
- Validate accident severity.
- Check latitude and longitude values.
- Validate distance and weather measurements.
- Verify the cleaned dataset.

### 6. Data Storage
- Save the cleaned dataset in Parquet format.
- Use Snappy compression.
- Read the saved Parquet files again.
- Compare the original processed DataFrame and Parquet read-back results.

## Data Transformations

The following transformations are performed:

| Transformation | Description |
|---|---|
| Null Handling | Identify and handle missing values |
| Duplicate Removal | Remove duplicate accident IDs |
| Timestamp Conversion | Convert timestamp columns into proper date-time formats |
| Text Cleaning | Remove unnecessary spaces |
| Year Extraction | Extract accident year |
| Month Extraction | Extract accident month |
| Hour Extraction | Extract accident hour |
| Duration Calculation | Calculate accident duration |
| Severity Classification | Convert severity values into readable labels |
| Parquet Storage | Store the processed dataset efficiently |

## Data Quality Checks

The project performs the following data quality checks:

- Total record count.
- Total column count.
- Missing value count.
- Exact duplicate record count.
- Duplicate accident ID count.
- Invalid severity values.
- Invalid latitude and longitude values.
- Invalid distance values.
- Invalid weather measurements.
- Final cleaned record count.

## Output Dataset

The final processed dataset is stored in Parquet format.

**Output Folder:** `us_accidents_parquet/`

Parquet provides:
- Columnar data storage.
- Efficient compression.
- Faster analytical queries.
- Schema preservation.
- Column pruning.
- Predicate pushdown.

## CSV vs Parquet

| Feature | CSV | Parquet |
|---|---|---|
| Storage Format | Row-based text | Columnar |
| Compression | Limited | Efficient |
| Schema | Not stored explicitly | Preserved |
| Query Performance | Slower for analytical queries | Faster for suitable queries |
| Storage Efficiency | Generally larger | Generally smaller |
| Column Selection | Reads text records | Supports column pruning |

## Project Structure

```text
US_Road_Accident_Project/
│
├── data/
│   └── US_Accidents_March23.csv
│
├── screenshots/
│   └── parquet_output.png
│
├── us_accidents_parquet/
│   └── Parquet output files
│
├── US_Road_Accident_Analysis_PySpark.ipynb
│
├── README.md
│
└── .gitignore
```

**Note:** The raw CSV and generated Parquet files should not be uploaded to GitHub because of their large size. Download the dataset when running the notebook and generate the Parquet output locally or in the notebook environment.

## Execution Instructions

1. Clone or download this GitHub repository.
2. Open the notebook `US_Road_Accident_Analysis_PySpark.ipynb`.
3. Open it in Google Colab or a compatible PySpark environment.
4. Install the required PySpark dependencies.
5. Download the US Accidents dataset.
6. Run all notebook cells in order.
7. Wait for data cleaning, transformation and analysis to finish.
8. Verify the final dataset.
9. Check the generated Parquet output.
10. Record the actual execution results.

## Results

Update the following table after successfully running the notebook.

| Metric | Result |
|---|---|
| Original CSV Size | To be updated |
| Original Row Count | To be updated |
| Original Column Count | To be updated |
| Missing Values | To be updated |
| Duplicate Records | To be updated |
| Duplicate Accident IDs | To be updated |
| Final Cleaned Records | To be updated |
| Final Column Count | To be updated |
| Parquet Read-back Count | To be updated |

## Challenges and Solutions

**1. Large Dataset Processing**

The dataset is approximately 3.06 GB, so PySpark DataFrames are used instead of loading the complete dataset into Pandas.

**2. Missing Values**

Missing values are identified and handled according to the importance of each column.

**3. Duplicate Records**

Duplicate accident IDs are identified and removed to improve data consistency.

**4. Data Type Conversion**

Explicit data types are applied to numeric, boolean and timestamp columns.

**5. Efficient Data Storage**

The cleaned dataset is saved in compressed Parquet format for efficient storage and analytical processing.

## Conclusion

This project demonstrates how Apache Spark can be used to process and analyze a large real-world traffic accident dataset.

It covers the complete data engineering workflow, including dataset ingestion, schema inspection, data quality assessment, data cleaning, transformation, validation and Parquet storage.

The project provides practical experience in distributed data processing and demonstrates the advantages of PySpark for handling large-scale datasets.

## Attribution

Dataset based on the US Accidents dataset by **Sobhan Moosavi et al.**

Original Dataset: [US Accidents – Hugging Face](https://huggingface.co/datasets/ch1khang/us-accidents-2016-2023)

Please retain appropriate attribution to the original dataset authors and follow the dataset repository's terms of use.
