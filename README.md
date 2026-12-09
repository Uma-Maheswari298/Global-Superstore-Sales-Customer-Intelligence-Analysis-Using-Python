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
 # **Dashboard 1**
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
  
# **Dashboard 2**
- **Profitability Analysis:** To identify the most profitable and loss-making products, sub-categories, and regions to improve business profitability.
- **Discount Impact Analysis:** To analyze how discounts affect sales and profitability and identify whether higher dscounts lead to reduced profits.
<img width="975" height="552" alt="image" src="https://github.com/user-attachments/assets/f9ae9902-ff99-4cb6-8e96-d9f84147810f" />

- **Descriptive Analysis:**
  - The company generated a total profit of 1.47M.
  - The overall profit margin is 11.61%.
  - The average discount offered is 14.29%.
  - A total of 7,671 orders resulted in losses.
  - Copiers is the most profitable sub-category, generating approximately 0.25M in profit.
  -	Phones and Bookcases are the next leading profit-generating sub-categories.
  -	The top five profitable products contribute approximately 91,945.60 in total profit.
  -	The bottom five loss-making products generate a combined loss of approximately 25,406.87.
- **Diagnostic Analysis:**
  - The Discount vs Profit scatter plot indicates that transactions with higher discount levels include several loss-making orders.
  - Excessive discounting may reduce profit margins, especially when the discount offered is not supported by sufficient sales volume.
  - The bottom five loss-making products show that some products generate sales but still result in negative profits.
  - Differences in regional and category-wise profit indicate that profitability is not consistent across all geographical areas.
  - Comparing the top five profitable products with the bottom five loss-making products helps identify differences in product-level financial performance.
- **Predictive Analysis:**
  - Historical profit trends can be used to estimate future profitability.
  - Products that consistently generate higher profits may continue to be important contributors to business revenue and profitability.
  - Products with repeated negative profit performance may continue to create financial losses if their pricing and cost structures remain unchanged.
  - Higher discount levels associated with negative-profit transactions indicate a need to monitor future discount strategies.
  - Historical regional and sub-category profitability can help estimate future business performance across different markets.

- **Prescriptive Analysis:**
  - Optimize Discount Strategy: Review discount levels for products and orders that generate losses. Avoid offering excessive 		    discounts without evaluating their impact on profit margins.
  - Focus on Profitable Products: Maintain effective pricing and inventory strategies for high-profit products such as Copiers,    	    Phones, and Bookcases.
  - Analyze Loss-Making Products: Investigate the bottom five loss-making products to identify whether product costs, pricing, 	   discounts, or shipping expenses are contributing to negative profits.
  - Reduce Loss-Making Orders: Analyze the 7,671 loss-making orders and identify the common factors responsible for negative profitability.
  - Improve Regional Profitability: Compare profit performance across regions and categories and develop suitable pricing and sales strategies for weaker areas.
  - Monitor Profit Margins: Regularly track profit margins across products and categories to ensure that increased sales are also generating sufficient profits.
  - Review Pricing Strategies: Consider revising product prices or reducing unnecessary operational costs for products that consistently generate losses.
   
# **Dashboard 3**
- **Product Performance Analysis:** To identify top-performing and low-performing products based on sales, quantity, and profit.
- **Customer Behaviour Analysis:** To understand customer purchasing patterns, identify high-value customers, and analyze customer contribution to overall sales.
<img width="984" height="557" alt="image" src="https://github.com/user-attachments/assets/e130a701-b19d-4357-adf2-1886f35b796a" />

- **Descriptive Analysis:**
	- The company generated 12.64M in total sales and 1.47M in total profit.
	- Approximately 178K product units were sold.
	- The dashboard identifies 796 unique customers.
	- Out of 796 customers, 795 are classified as one-time customers and only 1 as a repeat customer.
	- Consumer customers contribute the highest sales at approximately 6.5M.
	- Corporate customers contribute approximately 3.8M, while Home Office contributes 2.3M.
	- The top 10 customers collectively generate approximately 3.39M in sales.
	- The top 10 customers placed a total of 356 orders.
- **Diagnostic Analysis:**
	- The extremely low repeat customer percentage may indicate challenges in customer retention, customer satisfaction, or post-purchase engagement.
	- Differences in sales and quantity across product sub-categories may be related to variations in customer demand and product preferences.
	- The Consumer segment generates higher sales than Corporate and Home Office, suggesting differences in purchasing patterns among customer segments.
	- Comparing top-performing and low-performing products helps identify differences in product demand and sales contribution.
	- Analyzing top customers based on sales, profit, and order count helps understand the contribution of high-value customers.
- **Predictive Analysis:**
	- Historical customer purchasing patterns can be used to estimate the likelihood of future repeat purchases.
    - Products with consistently higher sales and quantity may continue to experience strong customer demand.
	- Historical segment-wise sales trends can help estimate future demand from Consumer, Corporate, and Home Office customers.
    - Customer purchasing frequency and order history can be used to identify customers who may become inactive.
	- Historical product sales and quantity data can support future product demand forecasting and inventory planning.
- **Prescriptive Analysis:**
	- Improve Customer Retention: Develop customer loyalty programs, personalized offers, and promotional campaigns to encourage one-time customers to make repeat purchases.
	- Understand Customer Behavior: Analyze previous purchase history and customer preferences to provide relevant product recommendations.
	- Focus on High-Performing Products: Maintain sufficient inventory for products with higher sales and quantity to meet customer demand.
	- Improve Low-Performing Products: Investigate products with lower sales and quantity. Consider reviewing product pricing, customer demand, and marketing strategies.
	- Strengthen Customer Relationships: Provide personalized offers and better customer engagement strategies for high-value customers.
	Segment-Based Marketing: Develop separate marketing strategies for Consumer, Corporate, and Home Office segments based on their purchasing patterns.
	- Encourage Repeat Purchases: Use follow-up communication, product recommendations, and targeted discounts to encourage customers to return and purchase again.
	- Optimize Inventory Planning: Use historical product sales and quantity data to maintain appropriate inventory levels and avoid overstocking or stock shortages.

# Dashboard 4**
- **Shipping Performance Analysis:** To evaluate shipping modes, delivery performance, and shipping costs to identify opportunities for improving shipping efficiency.
- **Return Analysis:** To analyze returned orders and identify products, categories, and regions with higher return rates.
<img width="1003" height="563" alt="image" src="https://github.com/user-attachments/assets/72d010e1-5c35-4836-a279-5955d416fc23" />

- **Descriptive Analysis:**
  - The company processed approximately 26K orders.
  - Total sales reached 12.64M.
  - The average shipping duration was 3.97 days.
  - A total of 1,079 orders were returned.
  - Standard Class recorded the highest average shipping duration at 5 days.
  - Standard Class contributed approximately 59.95% of total sales.
  - Office Supplies recorded the highest displayed return order count at 806.
  - Labels recorded the highest return rate among the displayed sub-categories at approximately 5.6%.
  - The yearly return rate decreased in 2013 and increased slightly in 2014 and 2015.
- **Diagnostic Analysis:**
	- Standard Class has a higher average shipping duration than other shipping modes, which may be related to its delivery service level.
	- Office Supplies records the highest return order count, indicating a need to investigate the products contributing to these returns.
	- Higher return rates in sub-categories such as Labels and Tables may be associated with product quality, customer expectations, product specifications, or order fulfillment issues.
	- Changes in yearly return rates may indicate differences in product mix, customer purchasing behavior, or operational performance.
	- Comparing shipping modes and delivery duration helps the business understand differences in shipping performance.
- **Predictive Analysis:**
  - Historical shipping durations can be used to estimate future delivery performance.
  - Sub-categories with consistently higher return rates may require closer monitoring for future return risks.
  - Historical yearly return trends can help estimate possible changes in future return rates.
  - Shipping mode-wise sales and order patterns can support future shipping demand estimation.
  - Historical return patterns can help identify products that may require additional quality checks.
- **Prescriptive Analysis:**
  - Improve Shipping Performance: Review the Standard Class shipping process to identify opportunities to reduce delivery duration and improve operational efficiency.
  - Investigate High Return Categories: Analyze Office Supplies products to identify the reasons behind their higher return order count.
	Reduce Sub-Category Returns: Investigate Labels, Tables, and Accessories to identify product-related issues and take corrective actions.
  - Improve Product Quality: Strengthen product quality checks and packaging processes to reduce damage-related returns.
  - Monitor Return Trends: Regularly track yearly return rates and identify changes in product return patterns.
  - Improve Order Fulfillment: Review picking, packing, and dispatch processes to minimize order errors and shipping-related issues.
  - Optimize Shipping Methods: Evaluate shipping mode performance and select suitable shipping methods based on customer requirements, delivery time, and operational costs.
  - Improve Customer Satisfaction: Provide accurate product descriptions, reliable delivery information, and better return handling procedures.
    
# **Conclusion**
- The Global Superstore Business Intelligence and Analytics project successfully demonstrates how historical business data can be transformed into meaningful insights using Python and Power BI.
- The four interactive dashboards provide a comprehensive view of sales performance, profitability, customer behavior, product performance, shipping efficiency, and return analysis.
- The analysis identifies important business opportunities, including improving sales in low-performing regions, reducing loss-making orders, strengthening customer retention, optimizing discount strategies, and minimizing product returns.
- By combining data preprocessing, exploratory data analysis, interactive visualization, and four types of business analytics, this project demonstrates the importance of data-driven decision-making in improving business performance.
- Overall, the project provides valuable insights and practical recommendations that can help the business improve operational efficiency, enhance profitability, and support sustainable growth.
  
# **Future Scope**
The project can be further enhanced through the following developments:
- Develop machine learning models to forecast future sales and profits.
- Build customer segmentation models to identify different customer groups.
- Develop customer churn prediction models to identify customers at risk of becoming inactive.
- Implement product demand forecasting to improve inventory planning.
- Develop return prediction models to identify products with a higher probability of being returned.
- Integrate real-time data to monitor business performance continuously.















   
