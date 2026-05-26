# 📊 Customer Retention & Churn Analysis Dashboard

## 🚀 Project Overview

This project focuses on analyzing customer behavior to identify:
- Customer churn patterns
- Retention trends
- Customer Lifetime Value (CLV)
- Regional performance
- Customer engagement behavior
- Factors affecting customer retention

The project was developed using **Python** and **Power BI** to generate actionable business insights and interactive dashboards.

---

# 🎯 Project Objectives

The main objectives of this project are:

✅ Analyze customer churn behavior  
✅ Identify factors affecting retention  
✅ Study customer engagement trends  
✅ Calculate Customer Lifetime Value (CLV)  
✅ Compare regional customer performance  
✅ Build interactive Power BI dashboards  
✅ Generate business recommendations to reduce churn  

---

# 🛠️ Tools & Technologies Used

| Tool / Technology | Purpose |
|-------------------|---------|
| Python | Data analysis & preprocessing |
| Pandas | Data cleaning & manipulation |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Power BI | Interactive dashboard creation |
| Excel | Initial data inspection |
| Jupyter Notebook | Development environment |

---

# 📂 Dataset Information

The dataset contains customer subscription and behavioral information.

## Dataset Columns

| Column Name | Description |
|-------------|-------------|
| Customer_ID | Unique customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| Region | Customer region |
| Subscription_Type | Basic/Premium plan |
| Monthly_Charges | Monthly subscription fees |
| Tenure_Months | Subscription duration |
| Total_Spend | Total customer spending |
| Churn | Customer churn status |
| Last_Login_Days | Customer inactivity |
| Support_Calls | Number of support requests |
| Payment_Method | Payment mode used |

---

# 🔄 Project Workflow

The project was completed in the following stages:

1. Data Collection  
2. Data Loading  
3. Data Cleaning  
4. Exploratory Data Analysis (EDA)  
5. Churn Analysis  
6. Retention Analysis  
7. Customer Lifetime Value Analysis  
8. Regional Analysis  
9. Dashboard Development  
10. Business Insight Generation  
11. Final Reporting  

---

# 🧹 Data Cleaning Process

The dataset was cleaned using several preprocessing techniques:

✅ Handling missing values  
✅ Removing duplicate records  
✅ Standardizing text columns  
✅ Converting data types  
✅ Handling invalid values  
✅ Detecting and removing outliers  

---

# 📌 Sample Data Cleaning Code

```python
import pandas as pd

# Load dataset
df = pd.read_csv("customer_churn_dataset.csv")

# Remove duplicates
df = df.drop_duplicates()

# Handle missing values
df = df.dropna()

# Convert data types
df['Tenure_Months'] = df['Tenure_Months'].astype(int)
```

---

# 📊 Exploratory Data Analysis (EDA)

EDA was performed to:
- Understand customer behavior
- Identify churn patterns
- Analyze customer engagement
- Study revenue trends
- Compare subscription performance

---

# 📈 Dashboard Overview

An interactive Power BI dashboard was created including:

✅ KPI Cards  
✅ Churn Distribution Analysis  
✅ Subscription-wise Churn Analysis  
✅ Regional Performance Analysis  
✅ Customer Lifetime Value Analysis  
✅ Support Call Analysis  
✅ Payment Method Analysis  
✅ Interactive Filters & Slicers  

---

# 📌 Key Performance Indicators (KPIs)

| KPI | Description |
|-----|-------------|
| Total Customers | Total customer count |
| Churn Rate | Percentage of churned customers |
| Retention Rate | Percentage of retained customers |
| Average CLV | Average customer lifetime value |
| Average Tenure | Average subscription duration |
| Total Revenue | Total revenue generated |

---

# 📉 Churn Analysis

## Key Insights

- Customers with low tenure showed higher churn.
- Basic subscription users churned more frequently.
- Customers with more support calls were likely to churn.
- Inactive customers had higher churn probability.

---

# 💰 Customer Lifetime Value (CLV) Analysis

## CLV Formula

```text
CLV = Monthly Charges × Tenure Months
```

## Insights

- Premium customers generated higher CLV.
- Long-term customers contributed most revenue.
- High-value customers showed better retention.

---

# 🌍 Regional Performance Analysis

## Insights

- Some regions showed better customer retention.
- High churn regions require customer engagement improvements.
- Regional revenue contribution varied significantly.

---

# 📞 Support Call Analysis

## Insights

- High support calls indicated customer dissatisfaction.
- Customers with frequent complaints showed increased churn.

---

# 💳 Payment Method Analysis

## Insights

- Payment methods influenced customer retention behavior.
- Certain payment methods had comparatively higher churn rates.

---

# 🔥 Correlation Analysis

Correlation analysis was performed between:
- Monthly Charges
- Total Spend
- Tenure
- Support Calls
- Last Login Days

## Key Findings

- Tenure positively impacted retention.
- Support calls positively correlated with churn.
- Total spend strongly affected customer value.

---

# 📷 Dashboard Features

The Power BI dashboard includes:

📌 KPI Cards  
📌 Donut Charts  
📌 Stacked Bar Charts  
📌 Clustered Column Charts  
📌 Correlation Heatmaps  
📌 Scatter Plots  
📌 Interactive Slicers  

---

# 💡 Key Business Insights

## Customer Insights
- Low engagement customers churn more frequently.
- Premium users are more loyal.
- Customer support quality strongly impacts retention.

---

## Revenue Insights
- Long-term customers generate stable revenue.
- High-value customers contribute significantly to business growth.

---

## Behavioral Insights
- Inactive customers have higher churn probability.
- Customer activity patterns affect retention.

---

# ✅ Business Recommendations

## Reduce Churn
- Improve customer support quality
- Create re-engagement campaigns
- Identify at-risk customers early

---

## Improve Retention
- Introduce loyalty rewards
- Offer annual subscription discounts
- Improve onboarding experience

---

## Increase Customer Lifetime Value
- Upsell premium plans
- Provide personalized recommendations
- Improve customer engagement

---

# 📁 Project Structure

```text
Customer_Retention_Project/
│
├── data/
│   └── customer_churn_dataset.csv
│
├── cleaned_data/
│   └── cleaned_customer_churn.csv
│
├── notebooks/
│   └── churn_analysis.ipynb
│
├── dashboard/
│   └── Customer_Churn_Dashboard.pbix
│
├── visuals/
│   ├── churn_distribution.png
│   ├── regional_analysis.png
│   ├── clv_analysis.png
│   └── correlation_heatmap.png
│
├── reports/
│   └── Customer_Retention_Report.pdf
│
└── README.md
```

---

# ▶️ How to Run the Project

## Step 1: Clone Repository

```bash
git clone https://github.com/your-username/customer-retention-analysis.git
```

---

## Step 2: Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn
```

---

## Step 3: Run Jupyter Notebook

```bash
jupyter notebook
```

---

# 🚧 Challenges Faced

Some challenges during the project included:
- Missing value handling
- Duplicate records
- Outlier detection
- Dashboard formatting
- Data consistency issues

These were solved using preprocessing and visualization techniques.

---

# 🔮 Future Improvements

Future enhancements can include:
- Machine Learning Churn Prediction
- Customer Segmentation
- Predictive Analytics
- Real-time Dashboards
- AI-based Retention Strategies

---

# 🎓 Learning Outcomes

Through this project, the following skills were developed:

✅ Data Cleaning  
✅ Exploratory Data Analysis  
✅ Data Visualization  
✅ Dashboard Development  
✅ Business Intelligence  
✅ Customer Analytics  
✅ Insight Generation  

---

# 📚 References

- Python Documentation
- Pandas Documentation
- NumPy Documentation
- Matplotlib Documentation
- Seaborn Documentation
- Power BI Documentation

---

# 👨‍💻 Author

**Ankit Ranga**
Data Analytics Intern  
