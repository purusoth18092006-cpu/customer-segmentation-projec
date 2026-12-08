# Customer Segmentation Project

Segmenting customers based on **demographics** and **purchasing behavior** using Python and `scikit-learn` (K-Means Clustering) to uncover purchase patterns, customer preferences, and actionable business insights.

## Project Objectives
- Perform customer clustering using **Python (`scikit-learn`)**
- Analyze **purchase patterns**, frequency, and **customer preferences**
- Visualize customer segments and key characteristics
- Derive targeted marketing insights for each customer segment

## Dataset Features
The dataset (`customer_data.csv`) includes both demographic and behavioral attributes:
- `CustomerID`: Unique customer identifier
- `Gender`: Customer gender
- `Age`: Customer age
- `Annual_Income`: Annual income of the customer
- `Spending_Score`: Assigned spending score (1–100)
- `Purchase_Frequency`: Number of purchases
- `Avg_Order_Value`: Average amount spent per order
- `Preferred_Category`: Most frequently purchased product category

## Tech Stack
- **Python 3**
- **Pandas & NumPy** – Data cleaning and preprocessing
- **Scikit-learn** – Feature scaling (`StandardScaler`) and K-Means clustering
- **Matplotlib & Seaborn** – Data visualization and cluster plotting

## Workflow
1. **Data Preparation & EDA**: Inspect distributions across age, income, spending score, and preferred categories.
2. **Feature Scaling**: Standardize numerical features using `StandardScaler`.
3. **Optimal Clusters (Elbow Method)**: Determine the optimal number of clusters ($K$) using WCSS / inertia.
4. **K-Means Clustering**: Assign each customer to a distinct segment.
5. **Segment Profiling & Visualization**: Plot clusters and analyze demographic and purchase behavior per segment.

## Key Customer Segments & Targeted Insights
- **High-Value Active Shoppers**: Young to mid-age customers with high income and high spending scores → *Target with VIP loyalty programs and early access to new launches.*
- **High-Income Conservative Buyers**: High income but lower purchase frequency and spending score → *Target with personalized value propositions and quality-focused campaigns.*
- **Budget Frequent Shoppers**: Moderate/lower income with frequent smaller purchases → *Target with bundle discounts, cashback, and everyday value deals.*
- **Low-Engagement Customers**: Lower spending score and purchase frequency → *Target with re-engagement emails and seasonal promotions.*

## How to Run
```bash
pip install -r requirements.txt
python create_dataset.py
python customer_segmentation.py
```
