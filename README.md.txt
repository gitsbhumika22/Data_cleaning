# Excel Data Cleaning Project

## Project Overview
This project demonstrates data cleaning and standardization techniques performed on a raw dataset using Excel and Google Sheets.

## Cleaning Steps Performed

### 1. Duplicate Removal
- Removed duplicate records using:
  Data → Remove Duplicates

### 2. Age Column Cleaning
- Used helper column to remove invalid ages
- Formula applied:
  =IF(C2="","",IF(OR(C2<=0,C2>100),"",C2))
- Invalid values were filtered and removed

### 3. Gender Standardization
- Converted M/F/Male/female into standard values
- Formula used:
  =IF(D2="","",IF(UPPER(D2)="M","Male",IF(UPPER(D2)="F","Female",D2)))

### 4. Email Validation
- Checked presence of '@' and '.'
- Formula:
  =OR(E1="",AND(ISNUMBER(SEARCH("@",E1)),ISNUMBER(SEARCH(".",E1))))

### 5. Phone Number Validation
- Validated phone numbers to allow only 10-digit numeric values
- Formula:
  =IF(AND(LEN(F2)=10,ISNUMBER(--F2)),"Valid","Invalid")

### 6. Purchase Amount Cleaning
- Removed invalid and negative values
- Formula:
  =IF(AND(ISNUMBER(H2),H2>0),H2,0)

### 7. Date Standardization
- Standardized all dates to dd/mm/yyyy format
- Used:
  Format → Number → Custom date

### 8. Missing Values
- Highlighted missing values for future customer confirmation

## Folder Structure
- `1_dirty_data/` – Raw dataset
- `2_cleaned_data/` – Cleaned dataset
- `3_formulas_applied/` – All formulas used

## Tools Used
- Google Sheets

## Author
Bhumika Bhoir
