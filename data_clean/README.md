# Cleaned Data
 
This folder is intended to contain the cleaned dataset used for the Online Retail II Recommendation System project.
 
## Cleaned Dataset
 
**File:** `online_retail_clean.csv`
 
The cleaned dataset was created from the original UCI Online Retail II dataset using the project's data cleaning notebook.
 
The cleaned dataset contains 776,914 transaction records and 8 variables.
 
## Data Cleaning
 
The following cleaning steps were performed:
 
- Combined the 2009–2010 and 2010–2011 datasets.
- Removed exact duplicate records.
- Removed transactions with missing Customer IDs.
- Removed canceled transactions.
- Removed transactions with zero prices.
- Removed selected non-product records, including postage, manual, and test entries.
- Verified that no missing values remained.
- Verified that quantities and prices were positive.
- Verified that InvoiceDate was stored in datetime format.
 
## File Availability
 
The cleaned CSV file is approximately 67 MB and is not included in this repository due to GitHub's browser file-upload size limitation.
 
The cleaned dataset can be reproduced by running the data cleaning notebook located in the `src` folder.
