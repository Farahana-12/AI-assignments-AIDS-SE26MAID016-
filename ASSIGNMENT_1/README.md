## Assignment 01 – Simple Reflex Agent

Project Title

## Air Quality Index (AQI) Monitoring Using a Simple Reflex Agent

# Objective

To process historical air-quality data, calculate AQI values for major pollutants, and classify the overall air quality using predefined condition-based rules. Technologies Used

Python
Pandas
NumPy
Visual Studio Code

# Dataset

Dataset file: air_quality_historical.csv
Contains 1,298 daily records from 1 August 2022 to 18 February 2026.
Attributes used: Date, PM10, PM2.5, Carbon Monoxide, Nitrogen Dioxide, Sulphur Dioxide, and Ozone.

# Methodology

Load the CSV dataset using Pandas.
Inspect the dataset, columns, data types, missing values, and duplicate records.
Convert the Date column into datetime format.
Handle missing pollutant values using interpolation, forward fill, and backward fill.
Define AQI breakpoints for the selected pollutants.
Create a function to calculate AQI using pollutant concentration and breakpoint values.
Calculate individual AQI values for PM2.5, PM10, CO, NO2, SO2, and O3.
Find the maximum pollutant AQI value for each record as the calculated AQI.
Classify the calculated AQI into an air-quality category.
Installation #command pip install pandas numpy used for installing all required libaries

# Conclusion :

successfully processes the historical air-quality dataset and calculates AQI values and categories based on the defined pollutant breakpoints.
