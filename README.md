End-to-End E-Commerce Customer Segmentation & Revenue Analytics
 (Python • PostgreSQL • Power BI)

This project presents an end-to-end analytics pipeline and executive reporting solution built with Python, PostgreSQL, and Power BI on a 3,900-row, 18-column e-commerce dataset. The workflow spans data quality auditing, statistical imputation, feature engineering, relational SQL querying across 12 business questions, and interactive business intelligence visualization to uncover patterns in customer segmentation, promotional usage, and revenue performance.
Project Overview & Architecture
The analytical pipeline follows a three-stage architecture designed to maintain a single source of truth from raw transactional data to executive reporting:
1. Exploratory Data Analysis & ETL (Python): Raw transactional records are loaded into pandas for structural inspection, missing-value imputation, schema standardization, redundancy elimination, and behavioral feature engineering before automated ingestion into PostgreSQL.
2. Relational Data Warehousing & SQL Analytics (PostgreSQL): Transformed tables are stored in PostgreSQL and queried across 12 structured business scenarios covering demographic revenue, subscription behavior, product rankings, discount sensitivity, seasonality, and regional performance.
3. Executive Business Intelligence (Power BI): A dynamic Power BI dashboard connects to the modeled dataset to deliver interactive filtering and real-time visibility into core KPIs, cohort distributions, and category revenue drivers.
Tech Stack
•	Programming & Data Manipulation: Python (pandas, SQLAlchemy)
•	Database & Query Engine: PostgreSQL
•	Business Intelligence & Visualization: Microsoft Power BI
Methodology & Key Findings
1. Data Cleaning, Validation & Feature Engineering (Python)
Data preparation began by inspecting the 3,900 records and 18 columns with df.info() and .describe() to profile distributions and identify missing values. To preserve distribution integrity without introducing outlier skew, 37 missing review_rating entries were imputed using category-level medians. All column names were standardized to snake_case, and multicollinearity checks confirmed a 100% overlap between promo_code_used and discount_applied, allowing promo_code_used to be safely dropped. Finally, demographic age_group cohorts and standardized purchase_frequency_days metrics were engineered before loading the cleaned DataFrame into PostgreSQL.
2. Business Transaction Analysis (PostgreSQL)
Twelve analytical SQL queries were executed in PostgreSQL to extract actionable insights across customer behavior, merchandising, and geography:
•	Revenue by Gender: Male customers generated $157,890.00 in total revenue, outpacing female customers who contributed $75,191.00.
•	High-Value Discount Shoppers: A targeted cohort of discount-using customers was isolated whose individual order values still met or exceeded the overall average purchase amount.
•	Top-Rated Products: Quality leaders ranked by average customer review rating were led by Gloves (3.86), Sandals (3.84), Boots (3.82), Hat (3.80), and Skirt (3.79).
•	Subscriber vs. Non-Subscriber Spend: Non-subscribers (2,847 customers) averaged $59.87 per order for $170,436.00 in total revenue, while subscribers (1,053 customers) averaged $59.49 per order for $62,645.00 in total revenue.
•	Shipping Speed & Order Value: Orders placed with Express shipping averaged $60.48, exceeding the $58.46 average order value observed for Standard shipping.
•	Revenue by Age Cohort: Revenue was led by Young Adult ($58,896.00) and Middle-aged ($58,643.00) shoppers, followed closely by Adult ($57,935.00) and Senior ($57,607.00) cohorts.
•	Repeat Buyer Subscription Rate: Among repeat buyers with more than five previous purchases, 2,518 remained non-subscribers compared to 958 active subscribers, highlighting a major conversion opportunity.
•	Customer Lifecycle Segmentation: Customers were classified by purchase history into Loyal (3,116), Returning (701), and New (83) tiers to map customer base maturity.
•	Top 3 Products per Category: Window-function rankings identified top sellers in Accessories (Jewelry, Sunglasses, Belt), Clothing (Blouse, Pants, Shirt), Footwear (Sandals, Shoes, Sneakers), and Outerwear (Jacket, Coat).
•	Highest Discount-Dependent Products: Promotional dependency analysis revealed that Hat (50.00%), Sneakers (49.66%), Coat (49.07%), Sweater (48.17%), and Pants (47.37%) relied most heavily on discounts.
•	Seasonal Revenue & Category Leaders: Clothing ranked as the top-grossing category across every season, with Spring ($27,692.00) and Winter ($27,274.00) generating higher revenue than Fall ($26,220.00) and Summer ($23,078.00).
•	Top 5 Geographic Markets: Regional ranking identified Montana ($5,784.00 across 96 orders), Illinois ($5,617.00 across 92 orders), California ($5,605.00 across 95 orders), Idaho ($5,587.00 across 93 orders), and Nevada ($5,514.00 across 87 orders) as the highest-grossing states.
3. Interactive Business Intelligence Dashboard (Power BI)
An interactive Power BI dashboard consolidates headline KPIs—tracking ~4K total customers, a $59.76 average purchase amount, and a 3.75 average review rating—alongside subscription share (73% non-subscribers vs. 27% subscribers). Stakeholders can use dynamic slicers for Subscription Status, Gender, Category, and Shipping Type to explore revenue and sales volume breakdowns across product categories and demographic age groups.
Strategic Business Recommendations
•	Accelerate Subscription Conversion: Introduce tiered membership benefits—such as member-only pricing, early seasonal access, or bundled shipping—targeted specifically at non-subscribed repeat buyers (previous_purchases > 5) to grow recurring revenue and lifetime value.
•	Build Structured Loyalty Progression: Deploy milestone-based rewards and personalized retention triggers for Returning buyers to reduce mid-funnel churn and transition high-potential shoppers into the Loyal tier.
•	Enforce Margin-Preserving Promotional Governance: Audit high-discount items to eliminate blanket markdowns on products that already convert well at full price, shifting instead toward minimum-spend thresholds or targeted promo codes to protect gross margins.
•	Leverage Top-Rated Products for Social Proof: Feature highest-rated SKUs and seasonal category leaders prominently on landing pages and acquisition campaigns to strengthen organic trust and conversion rates.
•	Focus Acquisition on High-Value Cohorts and Channels: Prioritize marketing spend toward top-performing age cohorts and Express shipping buyers who demonstrate stronger purchase urgency and higher average order values.
