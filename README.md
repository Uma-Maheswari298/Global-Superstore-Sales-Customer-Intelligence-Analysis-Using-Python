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
   
 # **Data Modelling**
 <img width="500" height="387" alt="image" src="https://github.com/user-attachments/assets/a958614f-96ac-4901-b002-c55172a7c123" />
 <img width="566" height="383" alt="image" src="https://github.com/user-attachments/assets/5287f4e2-5122-4d66-a256-e6015bb07cd9" />
 
 # **Analysis and Visualizations**
  - **Sales & Revenue Analysis:** To analyze overall sales and revenue trends across different years, months, regions, and product             categories.
  - **Regional Performance Analysis:** To evaluate sales and profit performance across different regions, country, and markets to              identify business growth opportunities.
  <img width="902" height="504" alt="image" src="https://github.com/user-attachments/assets/0842f983-e557-4f38-a86e-7df7dc5b05b7" />
  
 - **Descriptive Analysis:**
   - 	The company generated total sales of 12.64M and total profit of 1.47M from approximately 26K orders.
   - 	Technology is the highest-performing category, contributing 4.7M in sales.
   - 	Phones is the leading sub-category, generating approximately 1.7M in sales.
   - 	Asia Pacific is the highest-performing market, with approximately 4.0M in sales.
   - 	The Caribbean region records the lowest sales among the displayed regions.
   - 	The dashboard indicates a YoY sales growth of 51.54%.
- **Diagnostic Analysis:**
    - 	Technology generates the highest sales compared with Furniture and Office Supplies, suggesting stronger sales contribution from this category.
    - 	Lower sales in regions such as the Caribbean may be associated with differences in customer demand, product availability, market reach, or distribution.
    - 	The difference in sales across markets indicates that customer purchasing patterns and market demand may vary geographically.
    - 	Comparing sales and profit across markets helps identify whether high sales are also contributing to higher profits.
    - 	Monthly sales comparisons help identify periods of higher and lower sales activity.
- **Predictive Analysis:**
     - 	The historical monthly sales trend shows variations across different months, with relatively higher sales activity in some later months.
     - 	The overall historical sales growth indicates positive sales momentum.
     - 	Technology may continue to be an important contributor to overall sales if its historical demand remains strong.
     - 	Lower-performing markets may continue to contribute less to total sales unless business strategies are improved.
     - 	Historical sales patterns can be used to estimate future sales demand and support inventory planning.
- **Prescriptive Analysis:**
     - 	Improve Low-Performing Regions: Develop targeted marketing campaigns and promotional offers in regions with lower sales, especially the Caribbean.
     - 	Focus on High-Performing Products: Maintain sufficient inventory of high-demand products such as Phones, Copiers, and other top-selling sub-categories.
     - 	Strengthen Market Performance: Focus on improving sales in lower-performing markets such as Africa while maintaining growth in Asia Pacific and Europe.
     - 	Improve Profitability: Monitor product pricing, discount levels, and operational expenses to improve the overall profit margin.
     - 	Optimize Inventory: Use historical monthly sales trends to plan inventory levels and avoid overstocking or stock shortages.
     - 	Improve Sales Strategy: Develop different marketing strategies based on regional demand and product category performance.
**Dashboard 2**
- **Profitability Analysis:** To identify the most profitable and loss-making products, sub-categories, and regions to improve business profitability.
- **Discount Impact Analysis:** To analyze how discounts affect sales and profitability and identify whether higher dscounts lead to reduced profits.
<img width="975" height="552" alt="image" src="https://github.com/user-attachments/assets/f9ae9902-ff99-4cb6-8e96-d9f84147810f" />
- **Descriptive Analysis:**
•	The company generated a total profit of 1.47M.
•	The overall profit margin is 11.61%.
•	The average discount offered is 14.29%.
•	A total of 7,671 orders resulted in losses.
•	Copiers is the most profitable sub-category, generating approximately 0.25M in profit.
•	Phones and Bookcases are the next leading profit-generating sub-categories.
•	The top five profitable products contribute approximately 91,945.60 in total profit.
•	The bottom five loss-making products generate a combined loss of approximately 25,406.87.
- **Diagnostic Analysis:**
•	The Discount vs Profit scatter plot indicates that transactions with higher discount levels include several loss-making orders.
•	Excessive discounting may reduce profit margins, especially when the discount offered is not supported by sufficient sales volume.
•	The bottom five loss-making products show that some products generate sales but still result in negative profits.
•	Differences in regional and category-wise profit indicate that profitability is not consistent across all geographical areas.
•	Comparing the top five profitable products with the bottom five loss-making products helps identify differences in product-level financial performance.
- **Predictive Analysis:**
•	Historical profit trends can be used to estimate future profitability.
•	Products that consistently generate higher profits may continue to be important contributors to business revenue and profitability.
•	Products with repeated negative profit performance may continue to create financial losses if their pricing and cost structures remain unchanged.
•	Higher discount levels associated with negative-profit transactions indicate a need to monitor future discount strategies.
•	Historical regional and sub-category profitability can help estimate future business performance across different markets.

- **Prescriptive Analysis:**
1.	Optimize Discount Strategy: Review discount levels for products and orders that generate losses. Avoid offering excessive discounts without evaluating their impact on profit margins.
2.	Focus on Profitable Products: Maintain effective pricing and inventory strategies for high-profit products such as Copiers, Phones, and Bookcases.
3.	Analyze Loss-Making Products: Investigate the bottom five loss-making products to identify whether product costs, pricing, discounts, or shipping expenses are contributing to negative profits.
4.	Reduce Loss-Making Orders: Analyze the 7,671 loss-making orders and identify the common factors responsible for negative profitability.
5.	Improve Regional Profitability: Compare profit performance across regions and categories and develop suitable pricing and sales strategies for weaker areas.
6.	Monitor Profit Margins: Regularly track profit margins across products and categories to ensure that increased sales are also generating sufficient profits.
7.	Review Pricing Strategies: Consider revising product prices or reducing unnecessary operational costs for products that consistently generate losses.








   
