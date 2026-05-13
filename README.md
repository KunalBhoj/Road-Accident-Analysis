# Road-Accident-Analysis
### Project Overview

This project focuses on analyzing road accident data using Power BI to identify accident patterns, casualty trends, road conditions, vehicle involvement, and environmental factors affecting road safety.

The dashboard provides interactive visualizations and key insights that help understand:

- Total accidents and casualties
- Year-over-Year (YoY) performance
- Monthly accident trends
- Urban vs Rural casualty distribution
- Road type and light condition impact
- Vehicle type analysis
- Weather and road surface condition effects
- Accident location mapping

### Dashboard Preview

<img width="1282" height="724" alt="Road Accident  Dashboard" src="https://github.com/user-attachments/assets/44c42a8f-3ad9-4f6f-b644-064b079d6529" />

### Tools & Technologies Used
- Power BI
- DAX (Data Analysis Expressions)
- Power Query
- Microsoft Excel
- Data Modeling

### Dataset Information

- Accident Date
- Accident Index
- Number of Casualties
- Vehicle Type
- Road Surface Conditions
- Weather Conditions
- Light Conditions
- Road Type
- Urban/Rural Area
- Accident Location

### Data Cleaning & Transformation

1. **Calendar Table Creation :**
   Created a separate calendar table using accident dates for time intelligence calculations.
  
   ```DAX
   Calendar = CALENDAR(MIN(Data[Accident Date]), MAX(Data[Accident Date]))
   ```

   Additional Date Columns :
  
    - Month Name

      ```DAX
      Month = FORMAT('Calendar'[Date], "mmm")
      ```
  
    - Year

      ```DAX
      Year = YEAR('Calendar'[Date])
      ```
  
    - Month Number

      ```DAX
      Month Number = MONTH('Calendar'[Date])
      ```
    
2. **Data Grouping & Categorization :**

   **Light Condition Grouping**

   Grouped:

    - Darkness - lighting unknown
    - Darkness - lights lit
    - Darkness - lights unlit
    - Darkness - no lighting

   Into:

    - Dark

   Grouped:

    - Daylight

   Into:

    - Day


   **Road Surface Condition Grouping**

   Grouped:

    - Frost/Ice
    - Snow

   Into:

    - Snow/Ice

   Grouped:

    - Flood
    - Wet/Damp

   Into:

    - Wet/Flood

   Grouped:

    - Dry

   Into:

    - Dry
  
   **Weather Condition Grouping**

   Grouped weather conditions into:

    - Fine
    - Rain
    - Snow
    - Other
  
   **Vehicle Type Grouping**

   Combined similar vehicle categories into broader vehicle groups for better visualization and analysis.

### DAX Measures Used

- Current Year (CY) Accidents  :
  ```DAX
  CY Accidents = TOTALYTD(COUNT(Data[Accident_Index]),'Calendar'[Date])
  ```

- Current Year (CY) Casualties :
  ```DAX
  CY Casualties = TOTALYTD(SUM(Data[Number_of_Casualties]),'Calendar'[Date])
  ```

- Previous Year (PY) Accidents :
  ```DAX
  PY Accidents = CALCULATE(COUNT(Data[Accident_Index]),SAMEPERIODLASTYEAR('Calendar'[Date]))
  ```

- Previous Year (PY) Casualties :
  ```DAX
  PY Casualties = CALCULATE(SUM(Data[Number_of_Casualties]),SAMEPERIODLASTYEAR('Calendar'[Date]))
  ```

- Year-over-Year (YoY) Accidents :
  ```DAX
  YoY Accidents = ([CY Accidents] - [PY Accidents]) / [PY Accidents]
  ```

- Year-over-Year (YoY) Casualties :
  ```DAX
  YoY Casualties = ([CY Casualties] - [PY Casualties]) / [PY Casualties]
  ```

### Data Modeling
Built a relationship between:

- Data[Accident Date]
- 'Calendar'[Date]

This enabled accurate time-based analysis and DAX calculations.

### Dashboard Features

#### KPI Cards
  - Total CY Casualties
  - Total CY Accidents
  - CY Fatal Casualties
  - CY Serious Casualties
  - CY Slight Casualties

#### Visualizations Included
  - Monthly Casualty Trend Analysis
  - Casualties by Vehicle Type
  - Casualties by Urban/Rural Areas
  - Casualties by Road Type
  - Casualties by Light Condition
  - Casualties by Location (Map Visualization)

### Key Insights
- Most casualties occurred in urban areas.
- Cars contributed to the highest number of casualties.
- Majority of accidents happened during daylight conditions.
- Single carriageway roads recorded the highest accident count.
- Casualties showed noticeable variation across months and years.

### Learning Outcomes
Through this project, I learned:

- Data cleaning and transformation in Power BI
- Creating calculated columns and DAX measures
- Time intelligence functions in DAX
- Data modeling and relationship building
- Interactive dashboard design
- Business insight generation through visualization

### Author
**Kunal Bhoj**

Aspiring Data Analyst | Power BI | SQL | Excel | Data Visualization | Python
