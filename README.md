# Excel--asg3

#HeaLthcare Data Analysis and Insights

#Overview

The Healthcare industry generate vast amounts of Data daily, providing valuable insights for healthcare providers and policymakers to improve patient care, allocate resources effectively, and manage healthcare costs.

This project aims to analyze a comprehensive healthcare dataset comprising medical examinations, hospitalization details, and customer profiles to extract insights into patient health profiles, medical histories, and  healthcare costs. By exploring relationships between various health metrics, identifying trends and visualizing key patterns , we aim to deliver actionable insights to healthcare stakeholders for informed decision-making through rigorous data cleaning, transformation, exploration, and analysis.


## Dataset Description

The analysis utilizes three data tables by a unique column "Customer ID";
- *Customer Names Table* : Customer Details
- *Medical Examination Table*: Patient medical metrics such as BMI,HBA1C,surgeries,smoker status,etc.
- *Hospitilization Details Table*: Admission and Geographic Details such as Hospital tier,City tier,State ID, Charges etc.


## Project Objectives & Workflow

##1. Data Cleaning
- *Missing Values*: Check missing values marked with '?' in each column of the “Medical Examinations” Table and "Hospitalization Details" Table.

- *Imputation*:
    - Replace missing ‘month’ values with Sep.
    - Replace missing ‘year’ with the overall column average rounded to the nearest integer.
    - Impute mssing values for 'smoker','Hospital tier', and 'City tier' using most frequent values.
    - Fill missing 'State ID' and 'Customer ID' with "Unknown"


##2. Data Transformation
- *Name Splitting*: Split full names in the 'Customer names' table into three distinct columns ; 'Title', 'First name', and 'Last Name' using 'Text to Columns'.
- *Data Standardization*: Clean non-numeric characters in "NumberOfMajorSurgeries" column in the “Medical Examinations” Table to a numerical data type. Clear the inconsistencies in 'Heart Issues' and 'Smoker' Status using 'Find & Replace'.
- *Categorization*:
       - **Create a new column 'Weight Status' : Categorize 'BMI' values into;
                               - Below 18.5 : Underweight
                               - 18.5 -24.9 : Normal Weight
                               - 25.0 - 29.9 : Overweight
                               - 30.0 and Above : Obesity
       - **Create another column 'Diabetes status' : Categorize 'HBA1C' levels into;
                               - Below 5.7 : Normal
                               - 5.7 - 6.4 : Prediabetes
                               - 6.5 and above : Diabetes
  - *Merge Columns *: Merge 'year','month' and 'date' columns into one column 'Date of Birth' in 'DD-MMM-YYYY' format using 'DATEVALUE()' Function.
  -  *Calculate customer 'Age' based on data collection reference date ('8th june 2023') using 'DATEDIF()' function.
  -  *Formatting*: Format the 'Charges' column as currency.


  ##3. Data Exploration, Analysis & visualization

   - * Merge all three tables into a new sheet named “Healthcare", using Customer ID as the common column, utilizing VLOOKUP.
   - *Distribution & History(Pie/Donut charts):
              -*Distribution of cancer history among smokers vs. non-smokers.
              -*Differences in total major surgeries and average Hba1C between patients with and without a history of transplants.
   - *Financial & Tier Comparison (Column/Bar charts):
              -* Variance of healthcare charges across different 'Weight Status' and 'Diabetes Status' categories.
              -*Average healthcare charges per hospital tier grouped by state.
   - *Trends & Correlation(Line/Scatter plot):
              -*Correlation analysis between 'Age' vs. 'BMI' and 'Hba1C'.
              -*Relationship between customer 'Age' and total healthcare 'charges'.



   ##4. Interactive Dashboard

    - *Build an interactive dashboard that consolidates all key insights using the above visualizations by adding slicers for the fields “Weight Status” and “Diabetes Status” to enable filtering across
all visualizations, supporting comparison of health outcomes and charges based on bodyweight and diabetes condition.


  ## Tools used:

    - *Microsoft Excel*: Data Cleaning, Data Transformation, Pivot Tables,Pivot Charts, Text to Columns, Flash Fill ,Functions( VLOOKUP(), DATEVALUE(), DATEDIF() ), and Dashboard Design.


  


  
  
  
  



