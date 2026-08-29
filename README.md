# RetailIQ --- E-commerce Sales, Customer & Delivery Intelligence
RetailIQ is an end-to-end **Data Science + Business Intelligence
project** built on the Brazilian Olist e-commerce dataset. The project
combines data understanding, cleaning, exploratory data analysis (EDA),
feature engineering, machine learning, and an interactive Power BI
dashboard to understand business performance and predict late
deliveries.

## Project Objective
The main objectives of RetailIQ are to:

-   Understand overall e-commerce sales and customer performance.
-   Analyze product categories and regional business activity.
-   Measure delivery performance and identify late-delivery patterns.
-   Engineer useful customer, seller, purchase-time, and delivery
    features.
-   Build a machine learning model to predict whether an order is likely
    to be delivered late.
-   Translate analytical and ML results into practical business
    recommendations.
------------------------------------------------------------------------

## Dataset
The project works with the Brazilian Olist e-commerce dataset and
combines information from multiple related tables:

-   Customers
-   Orders
-   Order Items
-   Products
-   Payments
-   Reviews
-   Sellers
-   Geolocation

The final analytical dataset contains multiple order-item-level records,
while order-level KPIs are calculated using distinct `order_id` where appropriate.
------------------------------------------------------------------------

## Project Workflow
```
Raw Olist Data
      ↓
Data Understanding
      ↓
Data Cleaning & Integration
      ↓
Exploratory Data Analysis
      ↓
Feature Engineering
      ↓
ML Model Training, Prediction & Evaluation
      ↓
Power BI Dashboard
      ↓
Business Insights & Recommendations
```
------------------------------------------------------------------------

## 1. Raw Olist Data
The project started with multiple Olist datasets containing information about customers, orders, products, payments, reviews, sellers, and geolocation.

These datasets served as the foundation for the complete analysis.

## 2. Data Understanding
The data-understanding stage examined:
-   Dataset shapes and columns
-   Data types
-   Missing values
-   Duplicate records
-   Unique customers, orders, states, cities, products, and sellers
-   Order-status distribution
-   Relationships between the Olist tables

The integrated dataset contains **99,441 unique orders** and **96,096
unique customers**.

## 3. Data Cleaning & Integration
The datasets were cleaned and integrated using common identifiers such as:

- order_id
- customer_id
- product_id
- seller_id

Important cleaning and preparation steps included:

-   Converting date columns to datetime.
-   Standardizing product-category column names.
-   Handling missing values where required.
-   Translating product categories into English.
-   Checking duplicates and data consistency.
-   Combining customer, order, product, payment, review, seller, and
    geolocation information.

Because a single order can contain multiple items, order-level metrics use distinct order_id where appropriate.
------------------------------------------------------------------------

## 4. Exploratory Data Analysis

EDA was performed across four main areas.

### Sales & Orders
The analysis identified:

-   **99,441 unique orders**
-   **96,096 unique customers**
-   Total revenue of approximately **16.01 million**
-   Average Order Value of approximately **160.99**

Order-status analysis showed that delivered orders make up the large
majority of orders.

### Product & Category Analysis
Product categories were analyzed by both sales activity and revenue.

Some of the highest-volume categories included:
-   Bed & Bath
-   Health & Beauty
-   Sports & Leisure
-   Furniture & Decor
-   Computers & Accessories

Revenue analysis also highlighted categories such as Health & Beauty and
Watches & Gifts among the strongest contributors.

### Customer Analysis
Customer behavior was analyzed using order frequency and spending.

The analysis identified:
-   **93,099 one-time customers**
-   **2,997 repeat customers**
-   Repeat customer percentage of approximately **3.12%**

### Delivery Analysis
Delivery performance was analyzed by comparing the actual customer
delivery date with the estimated delivery date.

The analysis found:
-   **8,715 late deliveries**
-   **7.91% late deliveries**
-   **92.09% delivered before the estimated date**

Delivery performance was also investigated across time, product
categories, and customer regions.
------------------------------------------------------------------------

## 3. Feature Engineering
The project created features for delivery, purchase timing, customer
behavior, seller behavior, and ML modeling.

### Purchase-Time Features
-   `purchase_year`
-   `purchase_month`
-   `purchase_dayofweek`
-   `purchase_hour`
-   `is_weekend`

### Delivery Features
-   `delivery_days`
-   `delivery_delay_days`
-   `is_late`

The ML target is:

``` text
is_late = 1  → delivery was later than the estimated date
is_late = 0  → delivery was not late
```

### Business Features

-   `total_item_cost`

### Customer Features

-   `customer_order_count`
-   `customer_total_spending`
-   `customer_avg_spending`

### Seller Features

-   `seller_order_count`
-   `seller_avg_item_price`

------------------------------------------------------------------------

## 4. Machine Learning --- Late Delivery Prediction

The machine learning problem is a **binary classification task**:
> Predict whether an order will be delivered late.

### ML Features

The final feature set contains 17 original features covering:
-   Price
-   Freight value
-   Payment installments
-   Product category
-   Payment type
-   Customer state
-   Seller state
-   Purchase timing
-   Customer behavior
-   Seller behavior

Categorical variables were one-hot encoded and numerical variables were
imputed and standardized.

### Data Split

The modeling workflow uses an order-level train/test split:

-   Training data
-   Validation data for threshold selection
-   Final test data

The split was performed using `order_id` so that records belonging to
the same order are not separated across training and testing.

### Models Evaluated

The project evaluated:

-   Logistic Regression
-   Random Forest Classifier

Class weighting was used because late deliveries are much less common
than non-late deliveries.

The model evaluation included:

-   Accuracy
-   Precision
-   Recall
-   F1-Score
-   ROC-AUC
-   Confusion Matrix

Threshold tuning was also explored to improve the balance between
precision and recall for identifying late orders.

The **Random Forest model** was used for the prediction-oriented
dashboard analysis, including predicted late orders and feature
importance.

------------------------------------------------------------------------

## 5. Power BI Dashboard

The final Power BI dashboard contains **5 pages**.

### Page 1 ---Executive Overview

Provides a high-level view of:

-   Total Sales
-   Total Customers
-   Total Orders
-   Early Delivery %
-   Late Delivery %
-   Sales trend
-   Top product categories
-   Regional sales performance

### Page 2 -- Sales & Customer

Focuses on:

-   Average Order Value
-   Average Customer Spending
-   Repeat Customers
-   Repeat Customer %
-   Revenue by product category
-   Top customers by spending

### Page 3 ---Delivery & Logistics

Focuses on:

-   Average Delivery Days
-   Average Delivery Delay
-   Late Orders
-   Maximum Delivery Days
-   Delivery trends
-   Late orders by category
-   Late orders by state
-   Delivery time vs. shipping window

### Page 4 -- ML Insights

Shows:

-   Predicted Late Orders
-   Predicted On-Time Orders
-   Model Accuracy
-   High-Risk Orders
-   Predicted late-order trends
-   High-risk product categories
-   High-risk states
-   Feature importance
-   Confusion Matrix

### Page 5 -- Business Insights & Actions

Converts the analytical and ML findings into practical actions:

1.  **Predict & Prevent Delivery Delays**
2.  **Improve High-Risk Categories**
3.  **Optimize High-Risk Regions**
4.  **Optimize Seller & Shipping Operations**

------------------------------------------------------------------------

## Key Business Insights

The analysis indicates several important business opportunities:

-   Delivery performance is generally strong, but late deliveries still
    represent a meaningful operational issue.
-   Customer retention is an important opportunity because the
    repeat-customer share is relatively small.
-   Delivery risk varies by product category and geography.
-   Seller and shipping-related factors provide useful signals for
    delivery-risk prediction.
-   ML predictions can be used to prioritize potentially risky orders
    before delivery problems occur.

------------------------------------------------------------------------

## Business Recommendations

### 1. Predict & Prevent Delivery Delays

Use ML predictions to identify orders with a higher risk of late
delivery and prioritize them for early processing and shipment.

### 2. Improve High-Risk Categories

Investigate product categories with higher delivery risk and review
seller handling time, inventory availability, and fulfillment processes.

### 3. Optimize High-Risk Regions

Focus on regions with higher delivery risk and review logistics
partners, routes, and delivery capacity.

### 4. Optimize Seller & Shipping Operations

Use seller- and freight-related signals to identify operational
bottlenecks and improve dispatch efficiency.

------------------------------------------------------------------------

## Tools & Technologies

### Programming & Data Analysis

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn

### Machine Learning

-   Scikit-learn
-   Logistic Regression
-   Random Forest
-   One-Hot Encoding
-   StandardScaler
-   Classification metrics

### Business Intelligence

-   Microsoft Power BI
-   DAX
-   Interactive dashboards
-   KPI cards
-   Bar charts
-   Line charts
-   Donut charts
-   ML insight visuals

### Development

-   Jupyter Notebook
-   VS Code
-   Git / GitHub

------------------------------------------------------------------------

## Project Structure

``` text
RetailIQ/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_eda.ipynb
│   └── 03_feature_engineering.ipynb
│
├── powerbi/
│   └── RetailIQ_Dashboard.pbix
│
├── images/
│   ├── executive_overview.png
│   ├── sales_customer.png
│   ├── delivery_logistics.png
│   ├── ml_insights.png
│   └── business_insights.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

> Large raw and processed datasets should generally not be committed
> directly to GitHub. The repository can contain the notebooks,
> dashboard, documentation, selected lightweight outputs, and
> screenshots needed to reproduce and understand the project.

------------------------------------------------------------------------

## Conclusion

RetailIQ demonstrates an end-to-end workflow from **raw e-commerce data
to business decision-making**.

The project combines:

**Data Analysis + Feature Engineering + Machine Learning + Power BI +
Business Recommendations**

The final goal is not only to understand historical e-commerce
performance, but also to use machine learning to identify delivery-risk
patterns and turn those findings into actionable operational decisions.

👨‍💻 Author
Sushant Kumar
