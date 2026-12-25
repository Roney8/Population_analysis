Population Analysis

Data cleaning and visualization project by Ronak Panchal.

Note: The data is synthetic (made-up) with real state and district names. It does not describe India's real population.

Objectives
Clean a raw population dataset
Study population growth from 2011 to 2025
Compare states on population, density, literacy and sex ratio
Present the findings with charts
Dataset

The raw file has 5,000 rows and 26 columns, covering 330 districts in 10 states.

File	Description
population_data_5000_raw.csv	Raw data with errors
population_data_clean.csv	Cleaned data (4,950 rows)
Population_Analysis_Report.docx	Final report
Data Cleaning
Fixed extra spaces and letter case in state names
Removed duplicate State, District and Year records
Removed commas from Population and treated outliers
Fixed negative death rates and literacy values above 100
Filled missing values with the district median
Corrected data types and recalculated Male, Female and Density
Tools

Python, pandas, Matplotlib, Seaborn

How to Run
bash
pip install pandas matplotlib seaborn
python cleaning.py
python charts.py
Key Findings (sample data)
Total population grew by about 18.1% from 2011 to 2025
Uttar Pradesh has the largest population, and Bihar the highest density
Kerala has the highest literacy and sex ratio
The average birth rate fell from 18.7 to 16.7 per 1,000
