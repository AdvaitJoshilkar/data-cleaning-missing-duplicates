# Data Cleaning: Missing Values & Duplicates

This project focuses on identifying missing values and duplicate records in a retail order dataset.

## Dataset
A 50-row order log containing customer orders with fields such as OrderID, CustomerName, Product, City, Price, and Quantity.

## Tasks Performed
- Identified missing values in each column
- Calculated total missing data percentage
- Detected rows containing missing values
- Found exact duplicate rows
- Identified business-level duplicates using key columns

## Key Insight
Business-level duplicate detection is more meaningful than exact matching because it captures repeated orders with different OrderIDs.

## Tools Used
- Python
- Pandas
- Google Colab
