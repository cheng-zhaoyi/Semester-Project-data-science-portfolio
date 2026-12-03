
# Cheng Zhaoyi – Data Science Portfolio

**Data Science Student | University of Macau**

Welcome to my Data Science Portfolio!

I am a Data Science student interested in using programming, statistical analysis, and data visualisation to investigate real-world problems and communicate meaningful insights.

This portfolio showcases my technical skills, academic projects, and experience in data science.

---

## About Me

**Name:** Cheng Zhaoyi  
**Student ID:** MC661221  
**University:** University of Macau

I am interested in:

- Data Science and Statistical Analysis.
- Python Programming.
- Environmental Data Analysis.
- Data Visualisation and Storytelling.
- Machine Learning and Analytical Modelling.

Through academic projects, I have developed practical experience in data processing, exploratory data analysis, statistical testing, modelling, and research communication.

## Technical Skills

| Category | Skills |
|---|---|
| Programming | Python |
| Data Processing | pandas, NumPy |
| Visualisation | Matplotlib, Seaborn, Folium |
| Statistical Analysis | SciPy, Pearson Correlation, Mann–Whitney U Test |
| Modelling | Generalised Additive Model (GAM) |
| Development | Jupyter Notebook |
| Version Control | Git and GitHub |

---

# Featured Project

## Exploring the Correlation Between Temperature and Ozone Pollution: A Case Study of Hong Kong (2020–2024)

**Course:** CISC7204 – Data Science and Data Visualization

**Class:** F – Team 01

**Project Period:** 2020–2024

**Status:** Completed

### 1. Project Background

This project investigates the relationship between daily maximum temperature and daily mean ozone (O₃) concentration in Hong Kong from 2020 to 2024.

We combined weather data from the Hong Kong Observatory (HKO) and air-quality data from the Environmental Protection Department (EPD).

The project explores whether higher temperatures are associated with higher ozone concentrations and whether this relationship varies across seasons.

### 2. Research Question

**To what extent is daily maximum temperature associated with daily ozone (O₃) concentration in Hong Kong (2020–2024), and is this association nonlinear and season-dependent?**

The analysis focuses on three sub-questions:

1. Do heatwave days (daily maximum temperature above 33°C) differ from normal days in ozone levels?
2. Does the temperature–ozone association differ across seasons?
3. Is temperature from 0 to 3 days earlier associated with ozone concentration?

### 3. Dataset Sources

**Hong Kong Observatory (HKO)**

Daily maximum temperature records from 2020–2024.

https://data.weather.gov.hk/

**Environmental Protection Department (EPD)**

Air-quality monitoring data, including O₃, PM2.5, and NO₂.

https://cd.epic.gov.hk/EPICDI/air/station/?lang=en

Both datasets are publicly accessible government data sources. Their original usage and attribution conditions should be followed.

### 4. Methods and Tools

The project followed a complete data science workflow.

**Data Collection and Cleaning**

- Collected temperature and air-quality data.
- Handled missing values.
- Converted measurement columns into numeric values.
- Aggregated monitoring-station observations into daily averages.
- Merged datasets by date.
- Created seasonal, heatwave, and lagged temperature variables.

**Statistical Analysis**

- Pearson correlation.
- Mann–Whitney U test.
- Seasonal analysis.
- Lag correlation analysis.
- Generalised Additive Model (GAM).

**Tools**

Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, Folium, pygam, and Jupyter Notebook.

### 5. Visualisations

The project generated 11 static figures and an interactive Folium map.

The following figures are stored in the `Project_Documents/` directory of the project repository.

#### Figure 1. Ozone Distribution Map

![Ozone Distribution Map](https://github.com/cheng-zhaoyi/Semester-Project-data-science-project/main/Project_Documents/01_Folium_Map_O3.jpg)

#### Figure 2. Monthly Temperature and Ozone Trends

![Monthly Temperature and Ozone](https://github.com/cheng-zhaoyi/Semester-Project-data-science-project/main/Project_Documents/02_Line_Temp_O3.png)

#### Figure 3. Correlation Heatmap

![Correlation Heatmap](https://github.com/cheng-zhaoyi/Semester-Project-data-science-project/main/Project_Documents/03_Correlation_Heatmap.png)

#### Figure 4. Heatwave versus Normal Days

![Heatwave Violin Plot](https://github.com/cheng-zhaoyi/Semester-Project-data-science-project/main/Project_Documents/04_Violin_Heatwave_O3.jpg)

#### Figure 5. Seasonal Ozone Boxplot

![Seasonal Ozone Boxplot](https://github.com/cheng-zhaoyi/Semester-Project-data-science-project/main/Project_Documents/05_Boxplot_Season_O3.png)

#### Figure 6. Seasonal Temperature–Ozone Relationship

![Seasonal Ozone Scatter](https://github.com/cheng-zhaoyi/Semester-Project-data-science-project/main/Project_Documents/06_Season_O3_Scatter.png)

#### Figure 7. Seasonal Lag Correlation

![Seasonal Lag Correlation](https://github.com/cheng-zhaoyi/Semester-Project-data-science-project/main/Project_Documents/07_Seasonal_Lag_Correlation.png)

#### Figure 8. Seasonal Ozone Exceedance

![Seasonal Ozone Exceedance](https://github.com/cheng-zhaoyi/Semester-Project-data-science-project/main/Project_Documents/08_Pie_Exceedance_Season.png)

#### Figure 9. GAM Nonlinear Relationship

![GAM Nonlinear Fit](https://github.com/cheng-zhaoyi/Semester-Project-data-science-project/main/Project_Documents/09_GAM_Nonlinear_Fit.jpg)

#### Figure 10. Monthly Temperature, Ozone and NO₂

![Monthly Temperature Ozone NO2](https://github.com/cheng-zhaoyi/Semester-Project-data-science-project/main/Project_Documents/10_Monthly_Temp_O3_NO2.png)

#### Figure 11. Smoothed Ozone and PM2.5 Trends

![Smoothed Ozone and PM2.5](https://github.com/cheng-zhaoyi/Semester-Project-data-science-project/main/Project_Documents/11_Area_Smoothed_O3.png)

[View the interactive Folium map](https://github.com/cheng-zhaoyi/Semester-Project-data-science-project/blob/main/Project_Documents/01_Folium_Map_O3.html)

### 6. Key Findings

**Finding 1 – Overall Temperature–Ozone Correlation**

The overall Pearson correlation between temperature and ozone was:

**r = -0.16**

This indicates a weak negative linear association.

In comparison, temperature and PM2.5 showed a positive correlation:

**r = 0.54**

**Finding 2 – Heatwave and Normal-Day Comparison**

Heatwave days were defined as days with maximum temperature above 33°C.

The Mann–Whitney U test produced:

- U statistic: 234,583.50.
- p-value: 3.77 × 10⁻⁹.

Since the p-value was below 0.05, the two ozone distributions differed statistically significantly.

Normal days had a higher median ozone concentration than heatwave days.

**Finding 3 – Seasonal Differences**

The seasonal analysis showed that:

- Summer had the highest temperatures but the lowest median ozone concentration, approximately 30 μg/m³.
- Autumn and Winter showed positive temperature–ozone associations.
- Summer showed a flat or slightly negative association.
- Winter and Spring showed stronger positive delayed temperature associations than Summer.

**Finding 4 – Ozone Exceedance**

For ozone concentrations above 70 μg/m³, the seasonal shares of all exceedance days were:

| Season | Share |
|---|---:|
| Autumn | 40.6% |
| Spring | 32.4% |
| Summer | 5.2% |

These values represent the share of all exceedance days contributed by each season.

**Finding 5 – Nonlinear GAM Relationship**

The unadjusted GAM estimated a peak predicted ozone concentration of approximately:

- 25.21°C.
- 65.3 μg/m³.

The predicted ozone concentration declined at higher temperatures beyond the estimated peak.

Overall, the findings indicate that the temperature–ozone relationship is not simply linear.

### 7. Limitations

Several limitations should be considered:

- The study covers only 2020–2024.
- COVID-19-related anomalies were not explicitly controlled.
- Daily averages may hide hourly ozone peaks.
- The GAM is not adjusted for all meteorological variables.
- NO₂ is only a proxy for discussing the possible NOₓ titration effect.
- Correlation does not establish causation.

Future research could include longer observation periods, more meteorological variables, and additional sensitivity analyses.

### 8. My Individual Contribution

**Cheng Zhaoyi – MC661221**

I was a member of the Code & Report Group.

My main contributions included:

**Data Cleaning and Modelling**

I co-led data cleaning and modelling with Tan Yanhua, preparing the weather and air-quality datasets for subsequent analysis.

**Mechanism Discussion**

I drafted the mechanism discussion section of the final report.

I focused on the monthly relationship between temperature, O₃, and NO₂ and explored why summer ozone concentrations remained relatively low despite high temperatures.

NO₂ was used as a proxy to discuss the possible NOₓ titration effect. The observed patterns are consistent with a possible mechanism, but they do not establish causation.

**Report Writing**

I also contributed to final report writing and APA 7th edition references.

### 9. Project Repository

The complete project code and supporting documents are available in the team repository.

[View Semester Project – Data Science Project](https://github.com/cheng-zhaoyi/Semester-Project-data-science-project)

The repository includes the Jupyter Notebook, requirements file, final report, presentation, proposal, work plans, meeting minutes, visualisations, and supporting documents.

### 10. Project Status

**Status: Completed**

The project has completed its main data processing, statistical analysis, visualisation, and final report.

The limitations and possible future improvements have also been documented.

---

# Portfolio Reflection

Through this project, I improved my ability to organise a data science project, process real-world datasets, conduct statistical analysis, and communicate findings through visualisations. I learned how to combine information from different sources and interpret results without making unsupported causal claims. I also gained experience in collaborative coding, report writing, and GitHub documentation. One area I would like to improve is reproducibility, particularly making data acquisition and execution instructions easier for others to follow. In future projects, I hope to explore more advanced statistical methods and strengthen my ability to communicate complex analytical findings clearly.
