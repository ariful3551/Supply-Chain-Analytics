# Supply Chain Analytics

An end-to-end Supply Chain Analytics project focused on understanding supply chain operations, analyzing business performance, discovering meaningful insights, and developing data-driven solutions using Python, MySQL, Machine Learning, and Streamlit.

## Project Overview

This project explores the DataCo Smart Supply Chain Dataset to understand business performance, customer behavior, order management, sales, shipping operations, and delivery performance.

The project follows a structured data analytics workflow, covering data understanding, data cleaning, outlier analysis, exploratory data analysis (EDA), SQL-based analysis, feature engineering, machine learning, and interactive dashboard development.

The main goal is to transform raw supply chain data into meaningful business insights and practical analytical solutions.

## Project Objectives

- Analyze supply chain and order management operations.
- Identify patterns in sales, profit, and customer behavior.
- Evaluate shipping and delivery performance.
- Investigate factors associated with late deliveries.
- Analyze business performance using Python and SQL.
- Apply machine learning techniques to relevant business problems.
- Develop an interactive dashboard for data-driven decision-making.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data analysis and programming |
| NumPy | Numerical computing |
| Pandas | Data manipulation and cleaning |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| MySQL | Database management and SQL analysis |
| Scikit-learn | Machine learning |
| Streamlit | Interactive dashboard development |
| Git & GitHub | Version control and project management |

## Dataset

**Dataset:** DataCo Smart Supply Chain Dataset

The dataset contains supply chain information related to:

- Orders and order management
- Customers and customer segments
- Products and sales
- Shipping modes and delivery status
- Market and geographic information
- Profit and order item performance

**Dataset Size:**
- Original records: 180,519
- Original columns: 53
- Cleaned columns: 47

## Project Workflow

1. Data Collection
2. Data Understanding
3. Data Cleaning and Preprocessing
4. Outlier Detection and Analysis
5. Exploratory Data Analysis (EDA)
6. Business Question Analysis
7. SQL-Based Analysis
8. Feature Engineering
9. Machine Learning
10. Model Training
11. Model Evaluation
12. Interactive Dashboard Development
13. Business Insights and Recommendations

## Project Structure

```text
Supply-Chain-Analytics/
│
├── dataset/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_outlier_analysis.ipynb
│   ├── 04_exploratory_data_analysis.ipynb
│   └── 05_business_questions.ipynb
│
├── reports/
│
├── sql/
│
├── models/
│
├── visuals/
│
├── dashboard/
│
├── requirements.txt
└── README.md
```

## Current Project Progress

### Completed

- [x] Project setup and repository creation
- [x] Dataset loading and initial understanding
- [x] Missing values analysis
- [x] Data cleaning and preprocessing
- [x] Outlier detection using IQR
- [x] Outlier visualization using Boxplot, Histogram, and KDE
- [x] Outlier investigation
- [x] EDA: Delivery Status distribution
- [x] EDA: Shipping Mode distribution
- [x] EDA: Customer Segment distribution
- [x] EDA: Market distribution
- [x] EDA: Order Item Quantity distribution
- [x] EDA: Sales distribution
- [x] Analysis visualization images saved in reports/

### In Progress

- [ ] Complete numerical distribution analysis
- [ ] Bivariate analysis
- [ ] Multivariate analysis
- [ ] Correlation analysis
- [ ] EDA findings and conclusion

### Planned

- [ ] Business question analysis
- [ ] MySQL database integration and SQL analysis
- [ ] Feature engineering
- [ ] Machine learning model development
- [ ] Model evaluation
- [ ] Streamlit dashboard
- [ ] Final business insights and recommendations

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/ariful3551/Supply-Chain-Analytics.git
cd Supply-Chain-Analytics
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

### 3. Activate the Environment (Windows)

```bash
.venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

## Learning Goals

This project is part of my practical learning journey in:

- Data Analytics and Exploratory Data Analysis
- Python Programming
- SQL and Database Management
- Statistical Analysis
- Machine Learning
- Business Intelligence
- Data-Driven Decision Making

## Author

**Ariful Islam**

- GitHub: [@ariful3551](https://github.com/ariful3551)

---

*This project is actively under development as a hands-on data analytics and portfolio project. Documentation, analysis, and features will be updated as development progresses.*