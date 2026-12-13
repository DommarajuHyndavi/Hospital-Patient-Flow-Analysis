# Hospital Patient Flow & Treatment Analysis

## Project Overview

This healthcare analytics project focuses on analyzing patient flow, treatment costs, hospital stays, readmission patterns, patient outcomes, and satisfaction using Microsoft Power BI.

The project transforms hospital data into an interactive, two-page dashboard designed to support healthcare performance monitoring and operational analysis.

## Business Objectives

- Analyze patient demographics and distribution across medical conditions.
- Evaluate treatment costs across medical conditions and procedures.
- Analyze average length of stay and hospital utilization patterns.
- Identify readmission patterns across medical conditions.
- Evaluate patient outcomes and satisfaction levels.
- Develop interactive dashboards for healthcare performance monitoring.

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- CSV Dataset
- GitHub

## Dataset Overview

| Attribute | Description |
|---|---|
| Data Source | Kaggle |
| Total Records | 984 |
| Total Columns | 10 |
| Domain | Healthcare Analytics |
| File Format | CSV |

### Dataset Attributes

- Patient_ID
- Age
- Gender
- Condition
- Procedure
- Cost
- Length_of_Stay
- Readmission
- Outcome
- Satisfaction

## Data Preprocessing and Validation

Data preparation and quality validation were performed using Power Query in Power BI Desktop.

- Imported the CSV dataset into Power BI.
- Promoted column headers and assigned appropriate data types.
- Validated 984 records across 10 attributes.
- Checked for missing values and data type errors.
- Verified the uniqueness of Patient IDs.
- Examined numerical ranges and categorical distributions.
- Identified potential limitations and unusual data patterns.

### Data Quality Results

| Validation Metric | Result |
|---|---:|
| Total Records | 984 |
| Unique Patient IDs | 984 |
| Missing Values | 0 |
| Duplicate Patient IDs | 0 |
| Data Type Errors | 0 |
| Valid Values | 100% |

## Key Performance Indicators (KPIs)

| KPI | Value |
|---|---:|
| Total Patients | 984 |
| Total Treatment Cost | $8.23M |
| Average Treatment Cost | $8.37K |
| Average Length of Stay | 37.66 |
| Readmission Rate | 26.83% |
| Average Satisfaction Score | 3.60 |

## Dashboard Overview

### Page 1: Patient Flow and Treatment Metrics

This dashboard provides an overview of patient demographics, treatment costs, readmission patterns, and patient distribution across medical conditions.

Key visualizations include:

- Healthcare KPI cards
- Gender distribution
- Readmission distribution
- Average treatment cost by gender
- Patient distribution by condition
- Readmission by condition
- Interactive gender and condition filters

![Patient Flow Dashboard](Screenshots/Patient_Flow_Dashboard.png)

### Page 2: Treatment and Patient Outcome Analysis

This dashboard focuses on treatment costs, medical procedures, patient outcomes, length of stay, and satisfaction.

Key visualizations include:

- Treatment cost by procedure
- Patient outcome distribution
- Average treatment cost and length of stay by procedure
- Average satisfaction score by condition
- Condition and procedure-level cost analysis
- Interactive procedure filter

![Treatment Outcome Dashboard](Screenshots/Treatment_Outcome_Dashboard.png)

## Key Business Insights

- The dataset contains 984 patients across 15 medical conditions and 15 treatment procedures.
- Approximately 26.83% of patients were recorded as readmitted.
- Female patients account for 53.25% of the patient population, while male patients account for 46.75%.
- Approximately 60.06% of patients were recorded as recovered, while 39.94% were classified as stable.
- Surgery and chemotherapy recorded the highest total treatment cost among the displayed procedures.
- The average patient satisfaction score was approximately 3.60.
- Patient counts were distributed almost evenly across medical conditions.
- Readmission patterns varied considerably across medical conditions.

## Business Recommendations

- Investigate medical conditions with higher readmission rates.
- Monitor treatment costs across procedures to identify resource-intensive treatments.
- Review prolonged hospital stays to understand potential resource utilization challenges.
- Evaluate conditions associated with lower patient satisfaction scores.
- Use patient outcome and readmission indicators to identify areas requiring further investigation.

These recommendations are exploratory and require validation with real-world hospital data before implementation.

## Dataset Assumptions and Limitations

- The dataset was obtained from Kaggle, but the original source URL is no longer available.
- The dataset's authenticity and redistribution permissions could not be independently verified.
- USD ($) is assumed for visualization purposes only because the original currency is unspecified.
- Length of stay is assumed to be measured in days.
- The dataset does not contain admission or discharge dates, limiting time-based analysis.
- The readmission observation period is not specified.
- Unusually uniform patient distributions and repeated treatment costs suggest that the dataset may be synthetic.
- The findings should be interpreted as portfolio-level analytical insights rather than verified clinical conclusions.
- The original dataset and Power BI file are not publicly distributed because dataset redistribution permissions are unconfirmed.

## Skills Demonstrated

- Data Preprocessing
- Data Quality Validation
- Power Query
- DAX Calculations
- Exploratory Data Analysis
- KPI Development
- Interactive Dashboard Development
- Healthcare Analytics
- Business Insight Generation
- Data Visualization

## Conclusion

This project demonstrates the application of Power BI, Power Query, and DAX to healthcare data analysis. It highlights the ability to validate data, develop interactive dashboards, monitor business KPIs, identify analytical patterns, and communicate findings while acknowledging dataset limitations.

## Author

**Hyndavi Dommaraju**

Aspiring Data Analyst

- [LinkedIn](https://www.linkedin.com/in/hyndavidommaraju/)
- [GitHub](https://github.com/DommarajuHyndavi)

