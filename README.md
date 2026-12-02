# Smoking & Health Analysis Dashboard (Power BI)

## Author
**Nalinaksha Sarma**

Data Analyst | Excel | SQL | Python | Power BI

## 1. Project Overview

This project focuses on analyzing the relationship between smoking habits, patient demographics, diagnosed organs, and recorded health conditions using Power BI. The objective is to transform patient health data into an interactive dashboard that helps users explore smoking patterns, understand the distribution of health conditions, and compare selected health indicators across different patient groups.

The dashboard is designed to support healthcare data exploration by presenting key patient metrics and visual insights through interactive charts, a matrix, and slicers.

## 2. Dataset Overview

The project uses a structured patient health dataset of 10,000 records named **Smoking_Health_Analysis** between time period 2021 to 2026.

**Dataset Fields:**

| Category | Columns |
|---|---|
| Patient Information | Patient_ID, Age, Gender, Region |
| Diagnosis Information | Diagnosis_Date, Diagnosed_Organ, Health_Condition |
| Smoking Information | Smoking_Status, Cigarettes_Per_Day, Years_Smoking |
| Health Measurements | Total_Cholesterol_mg_dL, Systolic_BP_mmHg, Diastolic_BP_mmHg, BMI, Resting_Heart_Rate_bpm |
| Derived Fields | Age Group, BP Risk Category |

**Analysis Scope:**

The dashboard covers the following areas:

1. **Patient Overview:** Total patients, current smokers, recorded organ cases, and recorded health conditions.
2. **Smoking Status Distribution:** Distribution of patients across Current Smoker, Former Smoker, and Never Smoked categories.
3. **Smoking Habits:** Average daily cigarette consumption by smoking status and the distribution of current smokers across age groups.
4. **Health Condition Analysis:** Distribution of recorded health conditions across diagnosed organs and smoking-status groups.
5. **Health Indicator Analysis:** Comparison of average cholesterol levels across blood pressure risk categories.

## 3. Tools Used

- **Microsoft Power BI Desktop**
- Power Query for data preparation
- DAX for measures and calculated columns
- Interactive Slicers and Filters
- Cards, Donut Chart, Column Charts, Bar Chart, and Matrix
- Data Visualization and Dashboard Design

## 4. Business Objectives

The main objectives of this project were:

- Identify the total number of patients and current smokers.
- Understand the distribution of patients by smoking status.
- Analyze average daily cigarette consumption across smoking-status groups.
- Examine the distribution of current smokers across different age groups.
- Explore the distribution of health conditions across diagnosed organs.
- Compare recorded health conditions across smoking-status categories.
- Analyze average cholesterol levels across different blood pressure risk categories.
- Provide interactive filtering to explore the data by patient demographics, diagnosis date, and health-related categories.

## 5. Data Preparation

Data preparation and transformation were performed before developing the dashboard.

**Key preparation steps:**

- Reviewed the dataset fields and their data types.
- Checked the patient, demographic, smoking, and health measurement columns for consistency.
- Prepared the data for analysis in Power BI.
- Used Power Query and the Power BI data model to support the dashboard's analytical requirements.

**Calculated Columns:**

Two additional categorical fields were created to support the analysis.

**1. Age Group**

Patients were categorized into four age groups:

- 18–29
- 30–44
- 45–59
- 60+

This classification helps compare smoking patterns across different age groups.

**2. BP Risk Category**

Blood pressure was categorized using systolic and diastolic readings:

| Category | Condition |
|---|---|
| High | Systolic BP > 130 OR Diastolic BP > 80 |
| Elevated | Systolic BP between 120–130 AND Diastolic BP between 70–80 |
| Lower Range | Systolic BP < 120 AND Diastolic BP < 70 |

This classification was created to compare cholesterol levels across different blood pressure categories.

## 6. KPI Definitions

The dashboard includes four KPI cards to provide an overview of the patient dataset.

| KPI | Result | Formula / Calculation |
|---|---|---|
| Total Patients | 10,000 (Dynamic) | Distinct count of `Patient_ID` |
| Current Smokers | 3,015 (Dynamic) | Distinct count of patients filtered by `Smoking_Status = "Current Smoker"` |
| Recorded Organ Cases | 7,227 (Dynamic) | Count of patients with a recorded diagnosed organ category |
| Recorded Health Conditions | 5,772 (Dynamic) | Count of patients with a recorded health condition |

**Note:** KPI values are calculated dynamically in Power BI and respond to the selected slicers. The dashboard focuses on patient and health-condition metrics rather than financial or sales KPIs.

## 7. Dashboard Preview

![Smoking & Health Analysis Dashboard](screenshots/Smoking%20Dashboard.png)

## 8. Dashboard Features

The dashboard provides a consolidated view of patient demographics, smoking habits, and health-related indicators.

**Key dashboard components:**

- **KPI Cards:** Display total patients, current smokers, recorded organ cases, and recorded health conditions.
- **Patient Distribution by Smoking Status:** A donut chart showing the distribution of patients among Current Smoker, Former Smoker, and Never Smoked categories.
- **Average Daily Cigarette Consumption by Smoking Status:** A column chart comparing average daily cigarette consumption across smoking-status groups.
- **Health Condition Distribution by Diagnosed Organ:** A column chart comparing recorded health conditions across diagnosed organs.
- **Average Cholesterol Levels by BP Risk Category:** A bar chart comparing average total cholesterol levels across blood pressure risk categories.
- **Current Smokers Across Age Group:** A column chart showing the distribution of current smokers across four age groups.
- **Health Condition Distribution by Smoking Exposure:** A matrix displaying health conditions against smoking-status categories, allowing comparison of patient counts.
- **Interactive Filtering:** Multiple slicers allow users to explore the dashboard based on selected demographic and health-related attributes.

## 9. How to Use the Dashboard

The dashboard contains six interactive slicers:

| Slicer | Purpose |
|---|---|
| Region | Filter patient records by geographical region. |
| Gender | Compare health and smoking patterns by gender. |
| Smoking Status | Filter between Current Smoker, Former Smoker, and Never Smoked. |
| Diagnosis Date | Select a diagnosis-date range to filter the records. |
| BP Risk Category | Explore patient records across different blood pressure risk categories. |
| Age Group | Analyze the data across different age groups. |

**Instructions:**

1. Open the `.pbix` file using Power BI Desktop.
2. Navigate to the dashboard page.
3. Select the required values from the slicers.
4. Observe how the KPI cards, charts, and matrix update according to the selected filters.
5. Use the clear-selection option in the slicers to restore the overall dashboard view.

## 10. Key Insights

The dashboard provides the following analytical insights:

1. **Smoking Status Distribution:** The donut chart compares the patient distribution across Current Smoker, Former Smoker, and Never Smoked categories, providing an overview of smoking-status composition.

2. **Age-wise Smoking Patterns:** The age-group analysis highlights how current smokers are distributed across the 18–29, 30–44, 45–59, and 60+ age groups.

3. **Cigarette Consumption:** The average daily cigarette consumption chart enables comparison of smoking intensity across smoking-status categories. The displayed values should be interpreted alongside the underlying cigarette-consumption data.

4. **Organ and Health Condition Distribution:** The diagnosed-organ chart and health-condition matrix provide a breakdown of recorded health conditions and allow comparisons across smoking-status groups.

5. **Cholesterol and Blood Pressure Categories:** The dashboard compares average cholesterol levels across Lower Range, Elevated, and High blood pressure risk categories.

6. **Interactive Exploration:** The combination of demographic, smoking, and health-related slicers makes it possible to explore how the displayed metrics change across different patient groups.

## 11. Recommendations

1. **Focus on Smoking Patterns Across Age Groups:** Use the age-group analysis to identify patient groups with higher numbers of current smokers and consider targeted awareness and smoking-cessation initiatives.

2. **Explore Health Conditions by Smoking Status:** Use the matrix to identify differences in the distribution of recorded health conditions across smoking-status groups. Further investigation with suitable clinical data would be required before drawing conclusions about causation.

3. **Monitor Blood Pressure and Cholesterol Indicators:** Use the comparison of cholesterol levels across BP risk categories to identify groups that may require closer clinical examination.

4. **Improve Patient Health Monitoring:** Healthcare organizations can use similar dashboards to monitor patient demographics, smoking patterns, and recorded health indicators more efficiently.

## 12. Conclusion

This project demonstrates how Power BI can be used to transform structured patient health data into an interactive analytical dashboard.

Through data preparation, calculated columns, DAX measures, and multiple visualizations, the dashboard provides insights into smoking-status distribution, cigarette consumption, age-wise smoking patterns, diagnosed organs, recorded health conditions, and cholesterol levels across blood pressure risk categories.

The final dashboard brings these different analytical perspectives together in a single interactive report, making it easier to explore patient data and identify patterns that may require further investigation.

## 13. Limitations

- **No Causal Conclusions:** The dashboard identifies patterns and comparisons but cannot establish that smoking directly caused a particular health condition.
- **Dataset Dependency:** The analysis is limited to the fields and records available in the supplied dataset.
- **Smoking Exposure Measurement:** Cigarettes consumed per day and years of smoking do not necessarily provide a complete measure of lifetime smoking exposure. In particular, former smokers may have zero current daily cigarette consumption despite having a history of smoking.
- **Limited Clinical Context:** The dataset does not provide a complete medical history, medication details, treatment outcomes, or other clinical factors that could influence health conditions.
- **Blood Pressure Classification:** BP Risk Category is based on the custom thresholds defined for this project and should not be treated as a clinical diagnosis.
- **Descriptive Analysis:** The dashboard focuses on descriptive analysis and does not include predictive modeling or statistical testing to establish causal relationships.

---

## Project Files
- **![Smoking & Health Analysis Dashboard.pbix](dashboard/Smoking%20%26%20Health%20Analysis%20Dashboard.pbix)** – Power BI project file containing the interactive dashboard and data model.
- **![CSV Dataset](data/Smoking_Health_Analysis.csv)** – Source dataset used for the analysis.
- **![Dashboard pdf](screenshots/Smoking%20%26%20Health%20Analysis%20Dashboard.pdf)** – Static preview of the completed dashboard.
