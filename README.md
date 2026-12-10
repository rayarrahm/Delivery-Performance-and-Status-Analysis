# Delivery-Performance-and-Status-Analysis
A project to analyse delivery service performance across various weather condition and on multiple delivery partner companies.

1.Project Overview
This project aims to analyse delivery performance and discover patterns of each delivery status. The analysis focuses on delivery success rate, weather influence on delivery, and delivery partner performance.

2. Business Problem and Objectives
The company's main goal is to maintain the quality and increase performance of the delivery service. Delayed or failed delivery might be an indication of a constraint so observation and evaluation from operational side, partnership, and environment to maintain good service quality is required.
Objectives:
  1. Overall delivery_status observation to map delivery_status data distribution.
  2. Identify correlation between various weather condition to delivery method to obtain favorable weather recommendation.
  3. Identify delivery performance from each deliver partner across various weather condition to evaluate each performance quality.

3. Dataset
Source     : Kaggle (https://www.kaggle.com/datasets/muhammadahmaddaar/delivery-logistics-dataset-india-multi-partner)
Format     : CSV
Main Table : Delivery_Logistics
Key Columns: delivery_partner, delivery_mode, weather_condition, dan delivery_status.

4. Tools
Microsoft Excel: Data cleaning, data exploratory, and data preparation
SQLite         : Data analysis and SQL query execution.
Tableau        : Data visualization

5. Analysis question
- How is the overall delivery_status data distribution?
- which delivery partners have the most and lowest success rates? 
- How does delivery_status differ across various weather condition?
- Which delivery_mode and weather combination has the highest success rate?
- How is the delivery distribution from delivery partners?

6. Key findings
a. Delivery status:
"Delivered" status reached the highest number with 18.331 packages delivered (73,32%) with "Delayed" status with 5.341 packages (21,36%) and "Failed" status as many as 1.328 packages (5,31%). Delivery number that does not reach delivered status has taken up over a quarter of the whole recorded delivery so operational evaluation is needed to increase delivery quality.
b. Weather condition:
Express delivery plan prone to failure rate above 10% if combined with adverse weather condition (stormy, foggy, dan rainy) compare to combining with favorable weather (Hot, Sunny, Clear) with failure rate around below 10%. This result indicate the combination between adverse weather condition with express plan has highest probability to fail or delay.
c. Delivery partner: 
Delhivery has the highest success rate of 75,2% compare to Expressbees with the lowest success rate of 71,73%. The 3,47 percentage points gap provide the benchmark for operational development.
d. Delivery method: 
Express delivery method has the highest failure rate of 14,42% which is higher than the same day method of 6,75% and way higher than standard and two days methode failure rate in which each method is not higher than 1%. Deeper analysis is needed with additional information to understand the cause of that number.

7. Business recommendations
Based on the dataset, the average delivery failure rate is the result of combinations between express delivery method and various adverse weather condition. Both factors hinder delivery process so that it takes longer time than scheduled. To solve delivery failure possibility, I recommend to integrate weather forecast application into our delivery company system to alert and recommend the best delivery method to avoid possibility of delayed or failed delivery.

8. Limitation
Dataset does not provide information about date column so it cannot gives information about delivery period. Moreover, dataset does not provide information about delivery road field so the analysis of failure rate is limited to percentage comparison between failed delivery to total delivery recorded. Original dataset has empty and inconsistent delivery duration and expected time column so it is considered non-existed and delivery evaluation is based only on customer rating column. 
