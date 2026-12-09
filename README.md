# Global-Superstore-Sales-Customer-Intelligence-Analysis-Using-Python
The Global Superstore Sales &amp; Customer Intelligence Analytics Using Python project focuses on analyzing global retail sales data to identify business trends, evaluate product performance, understand customer purchasing behaviours, and improve business decision-making.
# Project Overview
- The Global Superstore Sales & Customer Intelligence Analytics Using Python is an end-to-end data analytics project focused on analyzing global retail transaction data to evaluate business performance and gain meaningful insights into sales, profitability, and customer behaviour.

- This project uses Python-based data analysis techniques to explore sales transactions across different countries, regions, product categories, and customer segments. It aims to identify sales trends, understand purchasing patterns, evaluate product performance, and discover factors affecting business profitability.

# 🎯 Project Intensions
- 1. **Sales & Revenue Analysis:** To analyse overall sales and revenue trends across different years, months, 
regions, and product categories. 
- 2. **Profitability Analysis:** To identify the most profitable and loss-making products, sub-categories, and regions 
to improve business profitability. 
- 3. **Customer Behaviour Analysis:** To understand customer purchasing patterns, identify high-value customers, 
and analyze customer contribution to overall sales. 
- 4. **Product Performance Analysis:** To identify top-performing and low-performing products based on sales, 
quantity, and profit. 
- 5. **Regional Performance Analysis:** To evaluate sales and profit performance across different regions, 
countries, and markets to identify business growth opportunities. 
- 6. **Discount Impact Analysis:** To analyze how discounts affect sales and profitability and identify whether 
higher discounts lead to reduced profits. 
- 7. **Shipping Performance Analysis:** To evaluate shipping modes, delivery performance, and shipping costs to 
identify opportunities for improving shipping efficiency. 
- 8. **Return Analysis**: To analyze returned orders and identify products, categories, and regions with higher 
return rates.
# **Dataset Information** 
 - Source                              : Awesome Public Dataset 
 - Dataset                             : Global Superstore Datase 
 - Dataset Link                     : https://github.com/Akash-yy/Data-Analysis Project/blob/master/global_superstore_2016.xlsx  
  - Geographical Coverage : Global (Multiple Countries & Cities) 
 - Format                              : Xlsx 
 - Domain                             : E-Commerce/ Retail 
 - Timeline                           : 2012 – 2015 
 - Number of Records       : 51290 transactions 
 - Number of Attributes    : 28 
# **Tools & Technologies**
 - Python – Data Cleaning, Data Preparation, Feature Engineering, EDA 
 - Power BI – Data  Modelling, KPI Calculation, Visualization, Dashboard Development
# **Data Pre-Processing**
 ## **Data Cleaning:**
 - **Postal Code column deleted:** 
  The Postal Code column contained 41,297 missing values out of 51,290 records (approximately 80.52%). Since a large proportion of the     data was missing, filling these values without reliable information could lead to inaccurate results.
- **City and State Column:** 
   Identified accented and special characters in the City and State columns. 
   Used Python's Unidecode library to convert accented characters into Standard English characters. 
   Improved consistency and readability of geographical data. 
   Standardized text values to support accurate location-based analysis.
# **Feature Engineering**
   |New Feature| Derived From | Description |
   |-----------|--------------|-------------|
   |Profit _Margin | Profit, Sales | Percentage of sales retained as profit, calculated as (Profit / Sales) × 100.|
   |Profit_Category | Profit | Classification of transactions into Profit or Loss based on the profit value. |
   |Sales_Per_Unit | Sales |  Average sales amount per unit, calculated as Sales / Quantity.|
   |Order_Year | Order Date | Year extracted from the Order Date.|
   |Shipping_Days | Ship Date, Order Date | Number of days taken to ship the order, calculated as Ship Date − Order Date.|
 # **Data Modelling **
 <img width="500" height="387" alt="image" src="https://github.com/user-attachments/assets/a958614f-96ac-4901-b002-c55172a7c123" />
 <img width="566" height="383" alt="image" src="https://github.com/user-attachments/assets/5287f4e2-5122-4d66-a256-e6015bb07cd9" />
 # **Analysis and Visualizations**
  - **Sales & Revenue Analysis:** To analyze overall sales and revenue trends across different years, months, regions, and product             categories.
  - **Regional Performance Analysis:** To evaluate sales and profit performance across different regions, country, and markets to              identify business growth opportunities.



   
