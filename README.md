# Project Summary

## 1. Dataset Size
The cleaned Titanic dataset contains 775 rows and 9 columns.

## 2. Removed Columns
The following unnecessary columns were removed:
- deck
- alive
- embark_town
- class
- who
- adult_male

These columns were removed to eliminate redundant or unnecessary information.

## 3. Missing Values Handling
- Age: Missing values were filled using the median age grouped by passenger class (pclass) and sex.
- Embarked: Missing values were filled using the mode (most frequent value).

## 4. Data Transformation
- Sex was mapped into numerical values (male = 0, female = 1).
- Survived and embarked were converted into categorical data types.
- Columns were renamed:
  - pclass → ticket_class
  - sibsp → siblings_spouses
  - parch → parents_children

## 5. Survival Analysis
The analysis examined survival rates:
- Overall survival rate.
- Survival rate by sex.
- Average fare by ticket class.
- Survival distribution by ticket class.

The results help identify differences in survival rates between passenger groups and the relationship between ticket class and survival.

## 6. Machine Learning Readiness
The dataset is now prepared for a Machine Learning workflow because missing values were handled, duplicate rows were checked, unnecessary columns were removed, and data types were transformed.

However, additional preprocessing, feature selection, and train-test splitting may still be required depending on the Machine Learning model.
