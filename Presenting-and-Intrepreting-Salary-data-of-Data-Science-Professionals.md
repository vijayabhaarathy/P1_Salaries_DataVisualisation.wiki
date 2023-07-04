## Introduction
Data visualisation is a critical part of Data Science which enables us to identify high performace areas, problem statements, ambiguities and recommendations. The objective of this work is to produce data visualisation using Power BI tool. 

## Dataset
The data used in this project is the [Data Science Salaries 2023](https://www.kaggle.com/datasets/arnabchaki/data-science-salaries-2023) dataset from Kaggle.

The dataset contains 3k+ records with below fields;
1. work_year: The year the salary was paid.
1. experience_level: The experience level in the job during the year
1. employment_type: The type of employment for the role
1. job_title: The role worked in during the year.
1. salary: The total gross salary amount paid.
1. salary_currency: The currency of the salary paid as an ISO 4217 currency code.
1. salaryinusd: The salary in USD
1. employee_residence: Employee's primary country of residence in during the work year as an ISO 3166 country code.
1. remote_ratio: The overall amount of work done remotely
1. company_location: The country of the employer's main office or contracting branch
1. company_size: The median number of people that worked for the company during the year

## Data Loading & Transformation
Using 'Get Data' function in Power BI, we imported the .csv file which is the dataset and go into the Power Query Editor (via 'Tranform Data') for cleaning and processing the data. 
While analysing the raw data, we observed that,
* There are no duplicate records in the dataset
* There are no empty/null records in the dataset
* 'Salary' field was removed as it was present in different currency values which would not be useful; instead, we have 'salary in USD' field, that can be used

So, in general, the dataset is clean in terms of completeness.

However, on further analysis, we see that most of the values are present in their abbreviated form, which if presented as such in dashboard/reports might be ambigous. Hence, we modified such values.
* remote_ratio: Modified the values as [0 -> Office; 50 -> Hybrid; 100 -> Remote]
* employment_type: Modified the values as [CT -> Contract; FT -> Full Time; FL -> Freelance; PT -> Part Time]
* company_size: Modified the values as [L -> Large; M -> Medium; S -> Small]
* A new field 'Work Location' with values ['onshore', 'offfshore'] was introduced and it was derived from fields 'company_location' & 'employee_residence'
* A new field 'Job Group' derived from 'job_title' was introduced 

It is also observed that the value of 'US' in 'country' field is an outlier in this dataset but cannot be overlooked as it holds the major share of the data.

## Data Analysis, Visualisation & Interpretation
### Average Salary
Given that the primary subject of the dataset is the salaries of data science professionals, we aimed to identify patterns in the lines of,
* Salary based on different job title
* Salary based on employment type
* Salary based on company's primary location
* Salary based on size of the company 
* Salary based on work location
* Salary based on work type

For all these visualisation, we have used bar graphs and have placed them in the page 'Average Salary' of the report.

While most of the patterns observed are as expected like,
* Senior designations receive higher salaries
* Full time employees earn more than the other types of employments
* Onshore employees are paid significantly higher than their offshore counterparts

Although, there were few observations which seemed different,
* Companies with medium size population pay more than large sized companies
* Employees working full time either from office or remote location earn significantly more than people working in hybrid mode

![](https://github.com/vijayabhaarathy/P1_Salaries_DataVisualisation/blob/main/Pg1_AverageSalary.png)

### Growth of DS Engineers
We have tried to identify the growth rate in the numnber of Data Science professionals since 2020 using bar and line graphs.
* The number of people moving in to Data Science roles is increasing significantly and has steeped from 2021 to 2022 
* It is observed that the average salary of data science professionals is also significantly increasing year on year 
* It is noted that more people move into data science roles across all countries as the time progresses

![](https://github.com/vijayabhaarathy/P1_Salaries_DataVisualisation/blob/main/Pg2_Growth.png)

### Disparity in Salary
The idea is to present an interactive dashboard, where we will be able to see the difference in salaries for individual job roles across location, work type, employment type. For this, we have used 'Slicer' in Power BI, which acts as a filter for all the presentations in the page.

While most of the patterns that have emerged align with the industry trends, it is important to note few disparities have been identified.
* Average salary of any job title is different for different country and if the employee works from onshore or offshore
* Except for the role of 'Director' there is a significant difference in the salary paid between onshore and offshore employees

![](https://github.com/vijayabhaarathy/P1_Salaries_DataVisualisation/blob/main/Pg3_Disparity.png)

## Conclusion
We find that Power BI is an efficient tool for data cleaning, processing and visualisation.

Based on the data presented, we can infer that,
* Data Science is a hot skill 
* There is an increasing number of positions and roles in the Data Science field
* Salary of Data Science professionals is increasing year on year
* There is disparity in the salary paid based on work location & work type


