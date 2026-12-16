# Supply Chain Analytics

An end-to-end Supply Chain Analytics project using Python, MySQL, Machine Learning, and Streamlit to understand operational performance, explore delivery issues, and discover business insights from supply chain data.

## 1. Project Goal

The goal of this project is to analyze supply chain operations and understand how sales, profitability, customer segments, markets, and shipping performance relate to one another.

The project focuses on:

- Understanding the structure and quality of supply chain data.
- Cleaning and preparing data for analysis.
- Identifying unusual values and investigating outliers.
- Exploring sales, profitability, customer, and delivery patterns.
- Identifying operational issues through business-focused analysis.
- Translating analytical findings into practical business recommendations.
- Building a foundation for further SQL analysis, Machine Learning, and an interactive dashboard.

## 2. Dataset

**Dataset:** DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS

- **Source:** [Kaggle — DataCo Smart Supply Chain](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis)
- **Original Publisher:** DataCo Global dataset published on Mendeley Data.
- **Main File:** `DataCoSupplyChainDataset.csv`
- **Raw Records:** 180,519
- **Original Columns:** 53
- **File Size:** Approximately 95.91 MB
- **Data Period:** 2015 – January 2018
- **Data Granularity:** Order-item level records.

The dataset contains information related to orders, customers, products, sales, discounts, profitability, shipping, delivery status, and geographical markets.

## 3. Data Disclaimer

This project uses a publicly available secondary dataset associated with DataCo Global. The analysis represents patterns observed in the available dataset.

The findings should not automatically be treated as verified current business performance or as proof of causal relationships. Correlation and observed associations are interpreted carefully.

**Original dataset reference:**

Constante, F., Silva, F., & Pereira, A. (2019). *DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS*. Mendeley Data, Version 5. DOI: 10.17632/8gx2fvg2k6.5.

## 4. Project Workflow

| Step | Notebook / Module | Purpose | Status |
|---|---|---|---|
| 01 | `01_data_understanding.ipynb` | Explore dataset structure, columns, data types, and quality | Completed |
| 02 | `02_data_cleaning.ipynb` | Handle data quality issues and prepare the cleaned dataset | Completed |
| 03 | `03_outlier_analysis.ipynb` | Detect and investigate numerical outliers | Completed |
| 04 | `04_exploratory_data_analysis.ipynb` | Perform univariate, bivariate, and multivariate analysis | Completed |
| 05 | `05_business_questions.ipynb` | Investigate business problems through analytical questions | Planned |
| 06 | SQL Analysis | Perform structured business analysis using MySQL | Planned |
| 07 | Machine Learning | Develop predictive models for relevant supply chain problems | Planned |
| 08 | Streamlit Dashboard | Present important KPIs and insights interactively | Planned |

## 5. Data Understanding Summary

The initial dataset contains 180,519 records and 53 columns.

The dataset covers several important areas of supply chain operations:

- **Order Information:** Order IDs, order dates, order status, and transaction details.
- **Customer Information:** Customer IDs, segments, and geographical details.
- **Product Information:** Product IDs, categories, prices, and quantities.
- **Sales and Profitability:** Sales, discounts, benefits, and profit ratios.
- **Shipping Information:** Shipping modes, scheduled and actual shipping days, and delivery status.
- **Geographical Information:** Markets, regions, and countries.

### Important Observations

- The dataset contains multiple categorical and numerical variables.
- Shipping and delivery information provides opportunities to investigate operational performance.
- Financial variables contain both positive and negative values.
- Date-related columns require appropriate datetime handling.
- Some columns contain personal information or are not necessary for the planned analysis.

## 6. Data Cleaning Summary

The raw dataset was examined and prepared before performing analytical work.

| Area | Action |
|---|---|
| Dataset Structure | Inspected rows, columns, and data types |
| Personal Information | Removed personal and credential-related fields |
| Unnecessary Columns | Removed columns not retained in the cleaned dataset |
| Date Columns | Converted relevant date columns into datetime format |
| Data Types | Reviewed and corrected data types where necessary |
| Output | Generated a cleaned dataset |

### Before and After Cleaning

| Metric | Raw | Cleaned |
|---|---:|---:|
| Rows | 180,519 | 180,519 |
| Columns | 53 | 47 |

No rows were removed during the cleaning process.

The cleaned dataset was saved as:

`dataset/processed/cleaned_supply_chain.csv`

## 7. Outlier Analysis

Outliers were identified using the **Interquartile Range (IQR)** method.

The analysis focused on the following numerical variables:

| Feature | Outliers | Percentage |
|---|---:|---:|
| Sales | 488 | 0.27% |
| Product Price | 2,048 | 1.13% |
| Benefit per Order | 18,942 | 10.49% |
| Order Item Profit Ratio | 17,300 | 9.58% |
| Order Item Discount | 7,537 | 4.18% |
| Sales per Customer | 1,943 | 1.08% |

### Profitability Investigation

The Order Item Profit Ratio distribution showed:

| Profit Category | Records | Percentage |
|---|---:|---:|
| Negative | 33,784 | 18.72% |
| Positive | 145,558 | 80.63% |
| Zero | 1,177 | 0.65% |

Among the Benefit per Order IQR outliers:

- 13,727 records (72.44%) had negative profit ratios.
- 5,215 records (27.56%) had positive profit ratios.

### Outlier Handling Decision

**No outlier records were removed or modified.**

Outliers can represent meaningful business situations, such as unusually high-value transactions or significant losses. Removing them without understanding their business context could hide important operational and financial information.

## 8. Exploratory Data Analysis (EDA)

EDA was performed to understand sales patterns, customer behavior, profitability, and delivery performance through categorical, numerical, univariate, bivariate, correlation, and multivariate analysis.

### 8.1 Categorical Analysis

#### Delivery Status Distribution

![Delivery Status Distribution](reports/q5_delivary_status_distribution.png)

**Observations:**
- Late delivery accounts for 54.83% of records.
- Advance shipping accounts for 23.04%.
- On-time shipping accounts for 17.84%.
- Canceled shipping accounts for 4.29%.

**Conclusion:** Late delivery is the most frequent delivery outcome in the dataset.

#### Shipping Mode Distribution

**Observations:**
- Standard Class is the most frequently used shipping mode (59.69%).
- Same Day is the least frequently used mode (5.39%).

**Conclusion:** Most records are associated with Standard Class shipping.

#### Customer Segment Distribution

**Observations:**
- Consumer represents 51.80% of records.
- Corporate represents 30.35%.
- Home Office represents 17.85%.

**Conclusion:** Consumer is the largest customer segment.

#### Market Distribution

**Observations:**
- LATAM has the highest number of records.
- Europe is the second-largest market.
- Africa has the lowest number of records.

**Conclusion:** The dataset contains an uneven distribution of records across markets.

### 8.2 Numerical Analysis

#### Sales Distribution

![Sales Distribution](reports/q10_salse_distribution.png)

**Observations:**
- Most sales values are concentrated between approximately 80 and 210.
- A secondary concentration appears between 280 and 410.
- The distribution is right-skewed.
- A few high-value transactions extend to approximately 1,500.

**Conclusion:** Sales are concentrated in lower ranges, with a small number of high-value transactions.

#### Benefit per Order Distribution

![Benefit per Order Distribution](reports/q11_benefit_per_order_distribution.png)

**Observations:**
- Mean Benefit per Order is 21.97.
- Median Benefit per Order is 31.52.
- The minimum value is -4,274.98.
- The distribution is strongly negatively skewed.

**Conclusion:** Extreme negative values influence the distribution and require business investigation.

#### Order Item Discount Distribution

![Order Item Discount Distribution](reports/q12_order_item_discount_distribution.png)

**Observations:**
- Most discount values are concentrated between 0 and 80.
- The highest concentration appears in the lower discount range.
- The distribution is strongly right-skewed.

**Conclusion:** Most transactions have relatively low discount amounts, while a smaller number have higher discounts.

#### Product Price Distribution

![Product Price Distribution](reports/q13_product_price_distribution.png)

**Observations:**
- Most product prices are concentrated in lower ranges.
- A secondary concentration appears around 300–400.
- The distribution is right-skewed.

**Conclusion:** Product prices are concentrated in lower ranges, with fewer high-priced products.

#### Shipping Delay Distribution

![Shipping Delay Distribution](reports/q14_shipping_delay_distribution.png)

**Observations:**
- Shipping Delay ranges from -2 to +4 days.
- A one-day delay is the most frequent value.
- Negative values indicate deliveries completed ahead of schedule.
- The distribution is approximately symmetric.

**Conclusion:** One-day delays are common, but the dataset also contains early deliveries.

### 8.3 Bivariate Analysis

#### Sales vs Customer Segment

**Observations:**
- Consumer has an average sales value of 204.22.
- Corporate has an average of 203.84.
- Home Office has an average of 202.34.
- Differences between the three segments are small.

**Conclusion:** Customer Segment alone does not show a substantial difference in average sales.

#### Shipping Mode vs Delivery Status

**Observations:**
- First Class has a late-delivery proportion of 95.32%.
- Second Class has a late-delivery proportion of 76.63%.
- Same Day has an on-time proportion of 49.70%.
- Standard Class has advance-shipping and late-delivery proportions of approximately 38%.

**Conclusion:** Delivery outcomes differ across shipping modes. First Class and Second Class deserve further investigation.

#### Sales vs Market

**Observations:**
- Europe has the highest average sales (216.36).
- USCA has the lowest average sales (196.38).
- LATAM and Pacific Asia have average sales around 199–201.
- Sales variability differs across markets.

**Conclusion:** Europe shows the highest average sales, although market-level differences should be interpreted alongside variability and outliers.

#### Discount Amount vs Profit Ratio

![Discount Amount vs Profit Ratio](reports/q18_discount_vs_profit_ratio.png)

**Observations:**
- Most transactions have discount amounts between 0 and 100.
- Repeated discount values create vertical stripes in the scatter plot.
- Repeated profit ratio values create horizontal bands.
- Both positive and negative Profit Ratios appear across different discount amounts.
- No clear linear relationship is visible.

**Conclusion:** Discount Amount alone does not explain transaction profitability. Other factors may also influence profit outcomes.

### 8.4 Correlation Analysis

#### Correlation Heatmap

![Correlation Heatmap](reports/q19_correlation_heatmap.png)

**Important Correlations:**

| Variables | Correlation |
|---|---:|
| Shipping Delay vs Late Delivery Risk | 0.7776 |
| Days for Shipping (Real) vs Shipping Delay | 0.6135 |
| Sales vs Product Price | 0.7899 |
| Order Item Discount vs Sales | 0.6174 |
| Benefit per Order vs Order Item Profit Ratio | 0.8237 |

**Observations:**
- Shipping Delay has a strong positive correlation with Late Delivery Risk.
- Sales and Product Price have a strong positive correlation.
- Benefit per Order and Order Item Profit Ratio are strongly positively correlated.

**Conclusion:** Several numerical variables show meaningful associations. However, correlation does not establish causation.

### 8.5 Multivariate Analysis

#### Market vs Shipping Mode vs Delivery Status

![Market vs Shipping Mode vs Delivery Status](reports/q20_market_shipping_delivery_heatmap.png)

**Observations:**
- First Class has a high late-delivery proportion across markets.
- Same Day has a relatively high on-time proportion.
- Second Class has a high late-delivery proportion.
- Standard Class has substantial advance-shipping and late-delivery proportions.
- Similar patterns appear across different markets.

**Conclusion:** Shipping Mode shows a more noticeable association with Delivery Status than Market in these comparisons.

#### Customer Segment vs Market vs Sales

![Customer Segment vs Market vs Sales](reports/q21_customer_segment_market_sales_heatmap.png)

**Observations:**
- Europe has the highest average sales across customer segments.
- Africa has comparatively low average sales for Consumer and Home Office customers.
- Segment-level average sales are relatively similar within markets.
- LATAM has the highest average sales for Corporate customers.

**Conclusion:** Market-level differences are more noticeable than customer-segment differences in this analysis.

#### Shipping Mode vs Shipping Delay vs Delivery Status

![Shipping Mode vs Shipping Delay vs Delivery Status](reports/q22_shipping_mode_delay_delivery_heatmap.png)

**Observations:**
- Second Class has the highest average delay among late deliveries (2.50 days).
- First Class and Same Day have an average delay of 1 day among late deliveries.
- Standard Class has an average delay of 1.51 days among late deliveries.
- Standard Class advance deliveries average 1.50 days early.

**Conclusion:** Shipping delay patterns vary by shipping mode and delivery status. Second Class late deliveries show the highest average delay in this comparison.

All charts and visualizations are available in the [reports](reports) directory.

## 9. Business Questions and Answers

The completed EDA provides initial evidence for several business questions.

| Business Question | Initial Finding |
|---|---|
| What is the main delivery performance issue? | Late delivery represents 54.83% of records. |
| Which shipping modes need further investigation? | First Class and Second Class show high late-delivery proportions. |
| Does customer segment strongly differentiate average sales? | Average sales are similar across the three segments. |
| Which market has the highest average sales? | Europe has the highest average sales. |
| Does discount amount alone explain profitability? | No clear linear relationship was observed. |
| Are outliers always bad data? | No. Some outliers are associated with meaningful negative-profit observations. |

These are initial analytical findings, not final causal conclusions. More detailed business-question analysis is planned in a separate notebook.

## 10. Key Findings

### Finding 1 — Late Delivery Is a Major Issue

More than half of the records are marked as late deliveries.

### Finding 2 — Shipping Mode and Delivery Outcomes Differ

First Class and Second Class have high late-delivery proportions, while Same Day has a higher on-time proportion in the observed records.

### Finding 3 — Europe Has the Highest Average Sales

Europe has the highest average sales among the five markets.

### Finding 4 — Profitability Contains Important Negative Values

Approximately 18.72% of records have a negative Order Item Profit Ratio. A large proportion of Benefit per Order outliers also have negative profit ratios.

### Finding 5 — Discount Alone Does Not Explain Profitability

The Discount Amount vs Profit Ratio scatter plot does not show a clear linear relationship.

### Finding 6 — Shipping Delay and Late Delivery Risk Are Strongly Associated

Shipping Delay and Late_delivery_risk have a correlation of 0.7776.

## 11. Business Recommendations

Based on the completed analysis, the following actions are worth investigating:

1. **Investigate Late Deliveries:** Review the operational causes behind the high proportion of late deliveries.
2. **Review First Class Performance:** Investigate why First Class records show such a high late-delivery proportion.
3. **Review Second Class Scheduling:** Examine the comparatively high average delay among late Second Class deliveries.
4. **Monitor Shipping Performance:** Track delivery outcomes across shipping modes and markets.
5. **Investigate Negative Profitability:** Review transactions with negative profit ratios and unusually low Benefit per Order.
6. **Improve Discount Decisions:** Evaluate discounting alongside product costs, pricing, and profitability rather than using discount amount alone.

These are investigation priorities based on observed patterns, not proven causes.

## 12. Limitations

- The analysis depends on the available dataset and its recorded variables.
- Observational relationships do not establish causation.
- Outliers were retained, so extreme values can influence summary statistics.
- Some business questions require deeper investigation beyond descriptive EDA.
- No predictive model or interactive dashboard has been completed yet.
- The dataset represents a historical period and should not be assumed to describe current supply chain operations.

## 13. Project Structure

```text
Supply-Chain-Analytics/
│
├── dataset/
│   ├── raw/                 # Original dataset files (not tracked by Git)
│   └── processed/           # Cleaned dataset files (not tracked by Git)
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_outlier_analysis.ipynb
│   ├── 04_exploratory_data_analysis.ipynb
│   └── 05_business_questions.ipynb  # Planned
│
├── reports/                 # Saved analysis charts and reports
├── sql/                     # MySQL analysis (planned)
├── models/                  # Machine Learning models (planned)
├── dashboard/               # Streamlit dashboard (planned)
├── visuals/                 # Project visual assets
│
├── .gitignore
├── requirements.txt
└── README.md
```

## 14. How to Run

### Prerequisites

- Python 3.x
- Git
- Jupyter Notebook or Visual Studio Code
- Required Python packages

### Step 1 — Clone the Repository

```bash
git clone https://github.com/ariful3551/Supply-Chain-Analytics.git
```

### Step 2 — Navigate to the Project

```bash
cd Supply-Chain-Analytics
```

### Step 3 — Create a Virtual Environment

```bash
python -m venv .venv
```

### Step 4 — Activate the Virtual Environment

Windows:

```bash
.venv\Scripts\activate
```

### Step 5 — Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6 — Download the Dataset

Download the dataset from [Kaggle](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis).

Place the main CSV file inside:

```text
dataset/raw/DataCoSupplyChainDataset.csv
```

### Step 7 — Run the Notebooks

Open the project in Jupyter Notebook or Visual Studio Code and execute the notebooks in numerical order.

The cleaned dataset is generated by the data-cleaning notebook and saved in `dataset/processed/`.

## 15. Tools and Technologies

| Category | Tools |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Development Environment | Jupyter Notebook, VS Code |
| Database | MySQL (planned) |
| Machine Learning | Scikit-learn (planned) |
| Dashboard | Streamlit (planned) |
| Version Control | Git, GitHub |

## 16. AI Assistance

AI tools may be used as development assistance for:

- Understanding technical concepts.
- Debugging and troubleshooting.
- Reviewing analytical approaches.
- Improving documentation and explanations.

The project analysis, code execution, interpretation, and final decisions are reviewed as part of the development process. AI assistance does not replace verification of analytical results.

## 17. Author

**Ariful Islam**

- GitHub: [ariful3551](https://github.com/ariful3551)
- Project Repository: [Supply-Chain-Analytics](https://github.com/ariful3551/Supply-Chain-Analytics)

---

*This project is being developed as a practical Data Analytics and Supply Chain Analysis portfolio project.*