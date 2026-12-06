## Assignment 02 – Sleep Health Agent

Project Title

## Sleep Health Assessment Using Lifestyle Factors

Objective
To implement a sleep health assessment system that calculates a sleep score based on sleep and lifestyle factors and classifies sleep health.
Technologies Used
- Python
- Pandas
- Jupyter Notebook

## Dataset

- Dataset file: Sleep_health_and_lifestyle_dataset.csv
- Contains 374 records and 13 attributes.
- Attributes used: Sleep Duration, Quality of Sleep, Stress Level, Physical Activity Level, and Heart Rate.

## Methodology
1. Load the CSV dataset using Pandas.
2. Inspect the dataset and its attributes.
3. Select the required sleep and lifestyle factors.
4. Convert the selected factors into scores.
5. Calculate the overall sleep score using weighted values.
6. Classify the sleep score into Good, Average, or Poor.
7. Display the calculated scores and categories.

Sleep Score Calculation
Factor	Weight
Sleep Duration	30%
Quality of Sleep	30%
Stress Level	15%
Physical Activity Level	15%
Heart Rate	10%

Sleep Classification Rules
Sleep Score	Category
80 and above	Good
60–79.99	Average
Below 60	Poor

Installation

pip install pandas

## Result

The system calculates a weighted sleep score based on different sleep and lifestyle factors and classifies sleep health into Good, Average, or Poor.

## Conclusion

This assignment demonstrates the use of Python and Pandas to assess sleep health using lifestyle factors, calculate a weighted sleep score, and classify sleep quality.
