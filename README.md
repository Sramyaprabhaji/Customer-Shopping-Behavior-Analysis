# 🛍️ Customer Shopping Behavior Analysis

An end-to-end **Data Analytics Project** focused on analyzing customer purchasing patterns, spending behavior, product preferences, and subscription trends using **Python, PostgreSQL, and Power BI**.

## 🎯 Project Overview

Analyzed **3,900 customer purchase records** to identify business trends, understand customer behavior, and generate actionable insights for data-driven decision-making.

## 📂 Dataset

- **Records:** 3,900
- **Columns:** 18
- **Missing Values:** 37 in Review Rating
- **Key Features:** Customer demographics, purchase details, product categories, discounts, ratings, shipping, and subscription status.

## 🛠️ Tools & Technologies

| Category | Technologies |
|---|---|
| Programming | Python, Pandas |
| Database | PostgreSQL, SQL |
| Data Analysis | EDA, Data Cleaning, Statistics |
| Visualization | Microsoft Power BI |
| Connectivity | SQLAlchemy, psycopg2 |
| Presentation | Gamma |

## ⚙️ Project Workflow

1. **📥 Data Loading & EDA:** Imported the dataset using Pandas and explored data structure, distributions, and statistical summaries.
2. **🧹 Data Cleaning:** Handled missing ratings using category-wise median imputation and standardized column names.
3. **🔍 Feature Engineering:** Created `age_group` and `purchase_frequency_days` for deeper analysis.
4. **🗄️ SQL Analysis:** Connected Python with PostgreSQL and performed 10 SQL queries to answer business questions.
5. **📊 Dashboard Development:** Built an interactive Power BI dashboard to visualize KPIs and customer trends.
6. **📑 Reporting & Presentation:** Prepared a project report and presentation using Gamma.

## 🔎 SQL Business Analysis

- Revenue by Gender
- High-Spending Discount Users
- Top 5 Products by Rating
- Shipping Type Comparison
- Subscribers vs. Non-Subscribers
- Discount-Dependent Products
- Customer Segmentation
- Top 3 Products per Category
- Repeat Buyers & Subscriptions
- Revenue by Age Group

## 📊 Power BI Dashboard

Developed an interactive dashboard featuring:

- Customer and purchase KPIs
- Revenue by product category and age group
- Subscription distribution
- Average purchase amount and review ratings
- Interactive filters for Gender, Category, Subscription Status, and Shipping Type

## 📈 Key Results

| Business Metric | Result |
|---|---:|
| 👥 Total Customers | **3,900** |
| 💰 Average Purchase Amount | **$59.76** |
| ⭐ Average Review Rating | **3.75** |
| 🔔 Subscribers | **1,053 (27%)** |
| 🏆 Loyal Customers | **3,116** |
| 📦 Express Shipping Average Spend | **60.48** |

## 💡 Business Recommendations

- 🎯 Increase subscription adoption through exclusive benefits.
- 🤝 Improve customer retention through loyalty programs.
- 💸 Optimize discount strategies.
- 🛒 Promote popular and highly rated products.
- 📢 Develop targeted marketing campaigns.

## 🚀 How to Run

1. Clone or download the repository.
2. Install dependencies:

   ```bash
   pip install pandas sqlalchemy psycopg2-binary jupyter
   ```

3. Create a PostgreSQL database named `customer_behavior`.
4. Configure database credentials.
5. Open `Untitled2.ipynb` in Jupyter Notebook.
6. Run notebook cells to clean and load the data into PostgreSQL.
7. Execute SQL queries using PostgreSQL.
8. Open the `.pbix` file in Power BI Desktop to explore the dashboard.

## 📁 Project Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── customer_shopping_behavior.csv
├── Untitled2.ipynb
├── Customer Behaviour Dashboard.pbix
├── Customer Shopping Behavior Analysis Report.pdf
└── README.md
```

## 📌 Project Deliverables

📂 Dataset  •  🐍 Python Notebook  •  🗄️ SQL Analysis  •  📊 Power BI Dashboard  •  📑 Project Report  •  📽️ Gamma Presentation

---

## 👨‍💻 Author

**Your Name**

🔗 [LinkedIn](YOUR_LINKEDIN_URL) | [GitHub](YOUR_GITHUB_URL)

⭐ If you find this project useful, don't forget to star the repository!
