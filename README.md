Breathing Easy? Seasons, Weather, and Air Pollution Across D.C.

MATH 014: Introduction to Data Science | Howard University | Fall 2026 Author: Clayton Detant

Project Description

The purpose of this project was to find out how much the seasons and the weather affect air pollution in Washington, D.C., and whether the monitoring station that collects the data changes that relationship.

Research question: What is the measurable relationship between changes in seasons and weather and the rate of pollution in the air across D.C.? And does the monitoring station used to collect the data impact this relationship?

To answer this, I broke the question into three parts:

Seasons: How do ozone levels change across the months and seasons?

Weather: How strongly are temperature, humidity, and wind speed related to pollution?

Stations: Does the monitoring station change these patterns?

I focused on three pollutants:

Ozone: a gas that forms when sunlight and heat react with pollution from cars and factories

PM2.5: tiny particles, like smoke and soot, that can get deep into the lungs

Nitrogen dioxide (NO₂): a gas that mostly comes from car exhaust
Dataset Information
	
Dataset name:	Air Quality History

Source:	Open Data DC, published by the D.C. Department of Energy and Environment (DOEE)

Original link	https://opendata.dc.gov/datasets/DCGIS::air-quality-history

Date downloaded was November 18


Description: The dataset contains daily air quality and weather readings from six monitoring stations across Washington, D.C., from January 1, 2022 to December 31, 2024. The original file has 57,759 rows and 30 columns. Each row is one daily reading for one measure at one station. The stations record 101 different measures, including regulated pollutants, weather conditions, and the chemical makeup of particle pollution.

For my analysis, I filtered the data down to the six measures my research question uses (ozone, PM2.5, NO₂, temperature, humidity, and wind speed), which left 16,283 rows.

Tools and Technologies

Python: programming language used for the analysis

pandas: loading, cleaning, filtering, and summarizing the data

Matplotlib: static charts (histogram, line charts, donut chart)

Seaborn: box plots, scatter plot with best-fit line, and correlation heatmap

Plotly: interactive charts with hover details

Jupyter Notebook: writing and running the code

Microsoft Word and PowerPoint: final report and presentation

Git and GitHub: version control and publishing the project

Key Findings

Ozone in D.C. follows a strong seasonal pattern as it peaks in June and July and is about twice as high in summer as in winter. Temperature had the strongest relationship with ozone of any weather measure (r = 0.67), while humidity and wind had little effect, and PM2.5 was only weakly tied to the weather. The monitoring station changed pollution levels slightly but not the overall pattern, since all three ozone stations rose and fell together each season and PM2.5 was nearly the same at every station. About two-thirds of days had "Good" air quality, but the June 2023 Canadian wildfire smoke caused D.C.'s worst day, when PM2.5 reached 111 µg/m³. Overall, when pollution happens in D.C. matters more than where it is measured.

Repository Contents and File	Description

README.md	This file: an overview of the project

Final_Project/Clayton_Detant_Final_Project.ipynb	Jupyter Notebook with all of the code that displays data loading, cleaning, exploratory analysis, visualizations, and interpretations

Final_Project/Clayton_Detant_Final_Project.html	HTML version of the notebook, so it can be viewed in a browser without running any code

Final_Project/Clayton_Detant_Final_Project.csv	The cleaned dataset used for the analysis (16,283 rows)

Final_Project/Clayton_Detant_final_project_report.pdf	Final written report explaining the method, visualizations, and conclusions

Final_Project/Breathing_Easy_DC_Air_Quality.pptx	Final presentation slides

Project Contributors: This was an individual project completed by Clayton Detant. I selected the dataset, wrote the research question, cleaned and filtered the data, performed the exploratory analysis, created all of the visualizations, and wrote the report and presentation.

Thank you to my MATH 014 instructor Professor Nerolu for guidance throughout the course and this project.
