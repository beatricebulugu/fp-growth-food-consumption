# Association Rule Mining on FAO GIFT Food Consumption Data

This repository contains the source code used for preprocessing and association rule mining
on individual food consumption data from the FAO GIFT initiative.

## Dataset
- Source: FAO Global Individual Food Consumption Data Tool (GIFT)
- Country: Romania
- Study: Romania – 2012 – DIETA PILOT Adults Study
- File used: consumption_user.csv (not included due to size)

## Methodology
- Data cleaning and preprocessing using pandas
- Transaction construction at individual-day level
- One-hot encoding of transactions
- Frequent itemset mining using the FP-Growth algorithm
- Association rule extraction using support, confidence, and lift

## Requirements
- Python 3.x
- pandas
- mlxtend

## Notes
The dataset is not included in the repository due to size and licensing constraints.
The notebook can be executed in Google Colab by uploading the corresponding CSV file.
