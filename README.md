📌 Introduction

Road accidents are one of the major causes of deaths and injuries across the world. Every year, millions of accidents occur due to a variety of factors including human error, road conditions, weather, and vehicle-related issues. For governments, policymakers, and road safety organizations, it is crucial to understand the underlying trends and causes of accidents in order to implement better safety measures, enhance traffic management systems, and reduce fatalities.

This project presents an interactive Road Accident Analysis Dashboard built using Power BI. The dashboard provides an end-to-end view of accident trends, their severity, geographic distribution, and conditions under which they occurred. It empowers stakeholders to monitor and evaluate road safety measures effectively.

The dataset used includes accident records with details such as date, day of the week, accident severity, number of casualties, number of vehicles involved, weather conditions, light conditions, road surface conditions, junction details, and vehicle types. Using this information, multiple perspectives of analysis have been designed to uncover meaningful insights.

🎯 Objectives

The primary objectives of this project are:

To analyze the frequency and trends of road accidents across different timeframes.

To categorize accidents based on severity (Fatal, Serious, Slight).

To identify accident-prone locations by district, city, or state.

To assess the impact of environmental conditions (weather, light, road surface).

To analyze the role of different vehicle types in accidents.

To evaluate the number of casualties and identify patterns that could inform preventive measures.

To provide policymakers with actionable insights to reduce road accidents and enhance safety.

🗂 Dataset Description

The dataset is derived from road accident reports, typically collected by traffic authorities. Below are the main attributes included in the dataset:

Accident_Index: Unique identifier for each accident.

Accident Date: Date of the accident.

Day_of_Week: Day on which the accident occurred.

Accident_Severity: Classification of accident as Fatal, Serious, or Slight.

Number_of_Casualties: Total casualties reported in the accident.

Number_of_Vehicles: Total vehicles involved.

Vehicle_Type: Type of vehicle(s) involved (Car, Taxi, Motorcycle, Van, etc.).

Junction_Detail: Details about the junction (T-junction, Crossroads, Roundabout, etc.).

Junction_Control: Control type at the junction (Traffic signal, Give way, Uncontrolled).

Light_Conditions: Daylight, Darkness with lights, Darkness without lights, etc.

Weather_Conditions: Fine, Rain, Snow, Fog, High winds, etc.

Road_Surface_Conditions: Dry, Wet, Icy, Snow, etc.

Road_Type: Single carriageway, Dual carriageway, One-way street, Roundabout, etc.

Speed_Limit: Speed limit in force where the accident occurred.

Urban_or_Rural_Area: Classification of the area.

Local_Authority (District/City): Administrative authority for the location.

Latitude/Longitude: Geographic coordinates for mapping accident locations.

This structured dataset makes it possible to conduct both descriptive analysis (what has happened) and diagnostic analysis (why it happened).

📊 Key Performance Indicators (KPIs)

The following KPIs were identified as critical to road accident analysis:

Total Accidents – Count of all reported accidents.

Accidents by Severity – Breakdown into Fatal, Serious, and Slight accidents.

Total Casualties – Number of casualties recorded.

Average Casualties per Accident – To measure the impact per event.

Total Vehicles Involved – To understand vehicle density in accidents.

Accidents by Vehicle Type – Distribution across cars, bikes, taxis, vans, buses, etc.

Accidents by Weather Condition – To see how weather affects accidents.

Accidents by Road Surface – Dry, Wet, Icy, etc.

Accidents by Light Condition – Daylight, Darkness (lit), Darkness (unlit).

Accidents by Road Type – Single carriageway, dual carriageway, roundabouts, etc.

These KPIs ensure that stakeholders can easily grasp the most important aspects of road accident data at a glance.

📑 Dashboard Design & Pages

The dashboard has been designed in multiple pages for structured analysis:

🔹 Page 1: Accident Overview

KPI cards: Total Accidents, Fatal Accidents, Serious Accidents, Slight Accidents, Total Casualties.

Trend chart: Accidents over months/years.

Pie chart: Accident severity distribution.

Bar chart: Casualties by accident severity.

🔹 Page 2: Geographic Analysis

Map visualization: Accidents across districts/cities using latitude/longitude.

Bar chart: Top 10 districts with the highest number of accidents.

Drill-through: District → City → Road type → Accident details.

🔹 Page 3: Environmental Conditions

Bar chart: Accidents by weather conditions (rain, snow, fog, clear, etc.).

Bar chart: Accidents by light conditions (day, night with lights, night without lights).

Bar chart: Accidents by road surface conditions (dry, wet, icy).

Heatmap: Day of week vs Time of day accident density.

🔹 Page 4: Vehicle Analysis

Bar chart: Vehicle type involvement (cars, motorcycles, taxis, vans, trucks, buses).

KPI: Average vehicles per accident.

Table: Vehicle type vs accident severity.

🔹 Page 5: Casualty Analysis

KPI cards: Total Casualties, Fatal Casualties, Serious Casualties, Slight Casualties.

Trend chart: Casualties over time.

Bar chart: Casualties by day of week.

Scatter chart: Vehicles involved vs Casualties.

🔹 Page 6: Insights & Recommendations

Key observations based on data.

Suggested interventions (speed monitoring, better lighting, road maintenance, awareness campaigns).

🔍 Insights from the Analysis

Some of the insights this dashboard aims to provide include:

Accident trends over time: Identifying peak months and high-risk periods.

Severity distribution: Understanding what proportion of accidents are fatal.

High-risk regions: Highlighting accident-prone districts and cities.

Conditions impact: Showing how weather, light, and road surface contribute to accidents.

Vehicle patterns: Highlighting which vehicles are most frequently involved.

Casualty patterns: Understanding the scale of human loss associated with different conditions.

🛠 Tools & Technologies

Power BI Desktop – For dashboard design and visualization.

Excel (.xlsx) – Raw dataset storage.

DAX (Data Analysis Expressions) – For KPI calculations and measures.

Power Query – For data cleaning and transformations.
🚀 How to Use the Dashboard

Clone or download this repository.

Open the .pbix file in Power BI Desktop.

Interact with the visuals by applying slicers for Date, Location, Vehicle Type, Weather, etc.

Explore accident trends, severity distribution, and geographic insights.

📌 Future Enhancements

Predictive Analysis – Using Machine Learning to predict accident hotspots.

Integration with live data – Connecting with traffic APIs or government datasets for real-time dashboards.

Mobile Optimization – Designing Power BI mobile views for field officers.

Comparative Analysis – Compare current year accidents with historical data.

Severity Prediction – Use AI models to estimate severity based on input conditions.

📖 Conclusion

This project demonstrates the power of data visualization in addressing real-world problems such as road accidents. By leveraging structured data and designing an intuitive dashboard, stakeholders can easily identify critical patterns and act upon them.

The Road Accident Analysis Dashboard empowers decision-makers with insights into accident trends, severity, environmental conditions, and geographic hotspots. With the right interventions guided by this analysis, it is possible to save lives, reduce accidents, and build safer roads for everyone.
