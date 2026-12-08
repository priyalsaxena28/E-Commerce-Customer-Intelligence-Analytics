# 🛍️ E-Commerce Customer Intelligence & Analytics

### Customer Segmentation | Revenue Intelligence | Retention Analytics | Business Intelligence

An end-to-end E-Commerce analytics project focused on understanding customer purchasing behaviour, evaluating customer value, analyzing retention patterns, and identifying revenue and product-level insights using Python, SQL/analytics workflows, and Power BI.

---

## 📌 Project Overview

The **E-Commerce Customer Intelligence & Analytics** project transforms raw online retail transaction data into actionable business insights.

The project began with **541,909 raw transaction records**. After data cleaning and preprocessing, **392,732 records** were retained for analysis, covering **4,339 unique customers**.

The objective was to move beyond basic sales reporting and understand the business behind the transactions:

- Who are the most valuable customers?
- Which customers are at risk of becoming inactive?
- How does customer retention change over time?
- Which products are frequently purchased together?
- How is revenue distributed across customers and products?
- Which markets contribute significantly to sales?
- What business actions can improve customer engagement and revenue performance?

The project combines customer analytics, sales analysis, product analysis, retention analysis, and business recommendations into a unified retail intelligence solution.

## 🎯 Business Problem

E-Commerce businesses generate large volumes of transactional data, but raw sales records alone do not explain customer value, purchasing behaviour, retention, or revenue concentration.

Businesses need to understand not only how much they sell, but also:

- Which customers generate the most revenue.
- How frequently customers return to purchase.
- Which customer segments require attention.
- How products contribute to overall sales.
- Which products are commonly purchased together.
- How revenue varies across markets and time periods.
- Where opportunities exist for customer retention and business growth.

This project addresses these challenges through structured data analysis, customer segmentation, behavioural analytics, and interactive business intelligence reporting.

## 🎯 Project Objectives

1. Clean and prepare large-scale online retail transaction data.
2. Analyze customer purchasing behaviour and transaction patterns.
3. Segment customers using RFM analysis.
4. Evaluate customer lifetime value (CLV).
5. Analyze customer retention using cohort analysis.
6. Identify frequently purchased product combinations using Market Basket Analysis.
7. Examine revenue concentration through Pareto analysis.
8. Analyze sales performance across countries, products, and time periods.
9. Examine return-related patterns.
10. Convert analytical findings into business recommendations.

## 📂 Dataset Overview

The project uses the **Online Retail dataset**, containing transactional records from an online retail business.

| Dataset Metric                  |   Value |
| ------------------------------- | ------: |
| Original transaction records    | 541,909 |
| Cleaned transaction records     | 392,732 |
| Unique customers                |   4,339 |
| Records retained after cleaning |  72.47% |

### Data Preparation

The original dataset was processed to prepare it for reliable analysis.

Key preparation activities included:

- Handling missing values.
- Cleaning and standardizing transaction data.
- Preparing customer and product attributes.
- Processing transaction-related fields.
- Preparing data for customer, sales, product, and retention analysis.

## 🛠️ Technology Stack

| Technology           | Application                                        |
| -------------------- | -------------------------------------------------- |
| Python               | Data analysis and preprocessing                    |
| Pandas               | Data manipulation and cleaning                     |
| NumPy                | Numerical operations                               |
| Matplotlib & Seaborn | Exploratory data visualization                     |
| Power BI Desktop     | Interactive dashboard development                  |
| Power Query          | Dashboard data preparation                         |
| DAX                  | Analytical calculations and KPIs                   |
| Jupyter Notebook     | Analysis workflow and documentation                |
| GitHub               | Project version control and portfolio presentation |

## 🔄 Project Methodology

### 1. Data Cleaning & Preprocessing

- Examined the original transaction dataset.
- Cleaned and prepared transaction records.
- Processed missing and inconsistent values.
- Prepared the cleaned dataset for downstream analysis.
- Retained 392,732 records from the original 541,909 records.

### 2. Exploratory Data Analysis

Performed exploratory analysis to understand:

- Overall sales performance.
- Customer purchasing patterns.
- Product-level sales distribution.
- Country-wise revenue contribution.
- Monthly sales trends.
- Return-related activity.

### 3. Customer Segmentation – RFM Analysis

Applied Recency, Frequency, and Monetary analysis to understand customer value and purchasing behaviour.

| RFM Metric | Meaning                                 |
| ---------- | --------------------------------------- |
| Recency    | How recently a customer made a purchase |
| Frequency  | How often a customer purchased          |
| Monetary   | How much a customer spent               |

RFM analysis helps distinguish valuable, loyal, recent, and potentially inactive customer segments.

### 4. Customer Lifetime Value (CLV)

Analyzed customer value through Customer Lifetime Value calculations.

The analysis supports understanding of:

- Customer contribution to revenue.
- Differences in customer value.
- High-value customer identification.
- Customer prioritization for retention strategies.

### 5. Cohort Retention Analysis

Grouped customers based on their first purchase period and examined subsequent purchasing activity.

This analysis helps understand:

- Customer retention patterns.
- Repeat purchasing behaviour.
- Changes in customer activity over time.
- Retention differences across customer cohorts.

### 6. Market Basket Analysis

Examined product purchasing combinations to identify products that frequently occur together in transactions.

Business applications include:

- Product bundling opportunities.
- Cross-selling strategies.
- Product placement decisions.
- Promotional recommendations.

### 7. Pareto Analysis

Applied Pareto analysis to understand revenue concentration and identify the contribution of major customers or products to overall business performance.

### 8. Business Recommendations

Converted analytical findings into business-oriented recommendations around customer retention, customer value, product performance, and revenue opportunities.

## 📊 Power BI Dashboard

The project includes an interactive Power BI dashboard supported by prepared analytical datasets and customer intelligence outputs.

The dashboard brings together multiple perspectives of online retail performance.

### Key Dashboard Areas

- Customer Analysis
- Customer RFM KPI Summary
- Customer Lifetime Value
- Cohort Retention
- Country-wise Sales
- Monthly Sales
- Product Analysis
- Return Analysis
- Business Recommendations

The dashboard is designed to help users explore customer behaviour, sales performance, product contribution, and retention patterns through an integrated reporting experience.

## 📁 Analytical Outputs

The project contains the following prepared CSV outputs:

| File                        | Purpose                                            |
| --------------------------- | -------------------------------------------------- |
| Business Recommendations    | Business-oriented insights and recommended actions |
| Cohort Retention            | Customer retention analysis                        |
| Country Sales               | Country-level sales analysis                       |
| Customer Analysis           | Customer purchasing behaviour                      |
| Customer CLV                | Customer lifetime value analysis                   |
| Customer RFM KPI Summary    | RFM segmentation and customer metrics              |
| Monthly Sales Online Retail | Monthly sales performance                          |
| Product Analysis            | Product-level sales analysis                       |
| Return Analysis             | Return-related analysis                            |
| Sales Data Cleaned          | Cleaned transaction dataset                        |

## 📈 Key Project Metrics

\<details>
\<summary>\<strong>Dataset Processing\</strong>\</summary>

- 541,909 original transaction records.
- 392,732 cleaned transaction records.
- 4,339 unique customers.
- 72.47% of original records retained after cleaning.

\</details>

\<details> \<summary>\<strong>Customer Intelligence\</strong>\</summary>

- RFM-based customer segmentation.
- Customer Lifetime Value analysis.
- Cohort-based retention analysis.
- Customer purchasing behaviour analysis.

\</details>

\<details> \<summary>\<strong>Revenue & Product Intelligence\</strong>\</summary>

- Country-wise sales analysis.
- Monthly sales analysis.
- Product performance analysis.
- Market Basket Analysis.
- Pareto-based revenue concentration analysis.
- Return analysis.

\</details>

## 📁 Project Structure

```text
E-Commerce-Customer-Intelligence/
│
├── Dashboard/
│   └── E-Commerce Customer Intelligence.pbix
│
├── Notebooks/
│   └── E-Commerce Customer Intelligence.ipynb
│
├── Data/
│   ├── Business Recommendations.csv
│   ├── Cohort Retention.csv
│   ├── Country Sales.csv
│   ├── Customer Analysis.csv
│   ├── Customer CLV.csv
│   ├── Customer RFM KPI Summary.csv
│   ├── Monthly Sales Online Retail.csv
│   ├── Product Analysis.csv
│   ├── Return Analysis.csv
│   └── Sales Data Cleaned.csv
│
├── Reports/
│   └── E-Commerce Customer Intelligence Report.pdf
│
└── README.md
```

*Folder names and filenames above describe the intended organization; adjust them to match the actual repository contents.*

## 🚀 Dashboard Access & Deployment

### 📊 Interactive Power BI Dashboard

[**Open E-Commerce Customer Intelligence Dashboard on Power BI Service**](https://app.powerbi.com/links/xdtJNwQM3I?ctid=56c1d497-700b-49cf-8f8d-3dd6b20d522f\&pbi_source=linkShare)

The dashboard has been published on Power BI Service.

**Access note:** The sharing link may require authorized organizational access depending on Power BI permissions. Public web embedding is not confirmed.

### 📄 Dashboard PDF Preview

[**📊 View / Download E-Commerce Customer Intelligence Dashboard (PDF)**](https://github.com/priyalsaxena28/Smart-Retail-Customer-Intelligence-Platform/blob/main/Ecommerce%20Customerce%20Intelligence%20Dashboards.pdf)

The PDF provides a static preview of the Power BI dashboard.

### 📂 GitHub Repository

[**View Complete Project Repository**](https://github.com/priyalsaxena28/Smart-Retail-Customer-Intelligence-Platform)

## 💡 Business Applications

The analytical outputs can support several retail business decisions:

| Business Area      | Potential Application                                  |
| ------------------ | ------------------------------------------------------ |
| Customer Retention | Identify customer groups requiring retention attention |
| Customer Value     | Prioritize high-value customer segments                |
| Marketing Strategy | Design targeted customer campaigns                     |
| Cross-Selling      | Identify product combinations for promotions           |
| Revenue Management | Understand revenue concentration                       |
| Product Strategy   | Evaluate product-level performance                     |
| Sales Planning     | Examine monthly and country-wise sales patterns        |

## ⚠️ Limitations & Disclaimer

- The project is based on historical online retail transaction data.
- Analytical observations describe patterns in the available dataset and do not guarantee future business outcomes.
- Customer Lifetime Value and segmentation results depend on the assumptions and methodology used.
- The Power BI PDF is a static dashboard preview; the Power BI Service report provides the interactive experience subject to access permissions.

## 👩‍💻 Author

**Priyal Saxena**

B.Tech – Computer Science and Engineering (AI & ML)

- **GitHub:** [priyalsaxena28](https://github.com/priyalsaxena28)
- **LinkedIn:** [Priyal Saxena](https://www.linkedin.com/in/priyal-saxena-b4002328a/)

---

**Customer Intelligence | Retail Analytics | Business Intelligence | Data-Driven Decision Making**

*Turning retail transaction data into meaningful customer and business insights.*
