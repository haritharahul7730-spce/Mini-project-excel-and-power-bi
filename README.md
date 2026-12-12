# Mini Project - Excel and Power BI

## Project Title
Health Data Analysis using Excel & Power BI

## Dataset
Row data.csv - 30,000 Rows

## Main Headings (A to U)
1. Age
2. Gender
3. Medical Condition
4. Glucose
5. Blood Pressure
6. BMI
7. BMI Category (Calculated)
8. Oxygen Saturation
9. Length of Stay
10. Cholesterol
11. Triglycerides
12. HbA1c
13. Smoking
14. Alcohol
15. Physical Activity
16. Diet Score
17. Family History
18. Stress Level
19. Sleep Hours
20. Age_Group (Calculated)
21. Glucose_Category (Calculated)

## Excel - Data Preprocessing
1. Removed Duplicates
2. Filled Missing Values
3. Fixed Typo: Hvoertension -> Hypertension (Ctrl + H)
4. Added 3 New Columns:

### Formulas Used:
- Age_Group: =IF(Age<30,"Young",IF(Age<50,"Middle","Old"))
- Glucose_Category: =IF(Glucose<100,"Normal",IF(Glucose<125,"Pre-Diabetic","Diabetic"))
- BMI_Category: =IF(BMI<18.5,"Underweight",IF(BMI<25,"Normal",IF(BMI<30,"Overweight","Obese")))

### Calculation:
- Used =AVERAGE() Formula for Age, Glucose, Blood Pressure, BMI
- Age Average = 54.67
- Glucose Average = 123.67
- Blood Pressure Average = 140.38

## Excel - Dashboard
Dashboard Sheet-il 3 Charts:
1. Bar Chart - Medical Condition Count
2. Pie Chart - BMI Category
3. Scatter Chart - Age vs BMI

## Key Findings
- Hypertension is the most common condition
- Most people are Overweight / Obese

## Dashboard Charts
![Bar Chart](bar%20chart.png)
![Pie Chart](pie%20chart.png)
![Scatter Chart](scatter.png)
