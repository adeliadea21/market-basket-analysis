# 🛒 Market Basket Analysis – Grocery Transactions

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />
</p>

## 📌 Project Overview

This project explores grocery shopping transactions to identify frequently purchased products and discover product combinations that customers tend to buy together.

Using **Market Basket Analysis (MBA)** and **Association Rule Mining**, this analysis aims to uncover purchasing patterns and translate them into actionable business insights that support inventory management, cross-selling, product placement, and bundling strategies.

The findings are presented through data visualizations and an interactive Tableau dashboard to help retailers make data-driven business decisions.

## 🎯 Project Objectives

The main objectives of this project are:

- 🔍 Identify the most frequently purchased products.
- 🛍️ Discover product combinations that frequently occur within the same transaction.
- 📊 Generate association rules using Support, Confidence, and Lift.
- 💡 Identify potential cross-selling and product-bundling opportunities.
- 📦 Provide recommendations for inventory planning and product placement.
- 📈 Visualize analytical findings through an interactive Tableau dashboard.

## 📂 Dataset Description

The dataset contains **38,765 transaction-item records** with three columns.

| Column | Description |
|---|---|
| `Member_number` | Unique identifier of the customer/member. |
| `Date` | Date when the purchase transaction occurred. |
| `itemDescription` | Name of the purchased product. |

**Dataset characteristics:**
- Total records: 38,765
- Total columns: 3
- Unique products: 167
- Total transactions after preparation: 14,963

The dataset records grocery purchases at the item level. Multiple products purchased by the same customer on the same date are grouped into one transaction.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| 🐍 Python | Data preparation, exploratory analysis, and association rule mining |
| 🐼 Pandas | Data manipulation and aggregation |
| 🧮 mlxtend | Transaction encoding, Apriori algorithm, and association rules |
| 📊 Matplotlib & Seaborn | Data visualization |
| 📐 SciPy | Statistical utilities during exploration |
| 📈 Tableau | Interactive dashboard development |
| 📓 Jupyter Notebook | Analysis environment |

## 🔄 Analysis Workflow

The project follows these analytical steps:

**1. Data Understanding**
- Explore dataset structure and dimensions.
- Inspect column names and data types.
- Understand the meaning of each variable.

**2. Data Cleaning**
- Convert `Date` into datetime format.
- Check missing values.
- Identify duplicate records.
- Remove duplicate rows to avoid potential bias in the analysis.

**3. Feature Engineering**
- Create `TransactionID` by combining `Member_number` and `Date`.
- Calculate `basket_size` to determine the number of products purchased in each transaction.

**4. Transaction Preparation**
- Group products based on `TransactionID`.
- Transform transaction data into a one-hot encoded format using `TransactionEncoder`.

**5. Frequent Itemset Mining**
- Apply the Apriori algorithm.
- Set a minimum support threshold of **0.1%** to identify frequent product combinations.

**6. Association Rule Mining**
- Generate association rules with a minimum confidence threshold of **10%**.
- Evaluate relationships between products using Support, Confidence, and Lift.

**7. Data Visualization**
- Analyze the most purchased products.
- Explore product combinations and association rules.
- Build an interactive Tableau dashboard to communicate key findings.

## 🧹 Data Preparation Results

The following data preparation steps were performed:

| Data Quality Check | Findings |
|---|---:|
| Original records | 38,765 |
| Duplicate records | 759 (1.96%) |
| Missing values | 0 |
| Records after removing duplicates | 38,006 |
| Unique products | 167 |
| Total transactions | 14,963 |

**Additional handling:**

- Converted the `Date` column into datetime format.
- Removed duplicate records to maintain data consistency.
- Retained basket size outliers because they may represent genuine variations in customer purchasing behavior rather than data entry errors.

## 📊 Key Findings & Insights

### 1. 🥛 Top 10 Most Purchased Products

The analysis identifies the products with the highest transaction support.

| Product | Support |
|---|---:|
| Whole milk | 15.79% |
| Other vegetables | 12.21% |
| Rolls/buns | 11.00% |
| Soda | 9.71% |
| Yogurt | 8.59% |

**💡 Key Insight:**

Whole milk is the most frequently purchased product, appearing in 15.79% of all transactions. Other vegetables and rolls/buns also have relatively high support, indicating their importance in customers' grocery shopping patterns.

### 2. 🛍️ Frequently Purchased Product Combinations

The analysis also identifies products that frequently appear together in the same transaction.

| Product Combination | Support |
|---|---:|
| Other vegetables + Whole milk | 1.48% |
| Rolls/buns + Whole milk | 1.40% |
| Soda + Whole milk | 1.16% |
| Whole milk + Yogurt | 1.12% |

The most frequent three-product itemset is:

**Sausage + Whole milk + Yogurt**, with approximately **0.15% support**.

**💡 Key Insight:**

Whole milk frequently appears in combination with several other grocery products. This suggests that whole milk may be a suitable complementary product for cross-selling and promotional strategies.

### 3. 🔗 Association Rule Mining

The analysis generated **130 association rules** using the Apriori algorithm.

One of the most notable rules is:

**Sausage + Yogurt → Whole milk**

| Metric | Result |
|---|---:|
| Support | 0.15% |
| Confidence | 25.58% |
| Lift | 1.62 |

**Interpretation:**

- **Support (0.15%):** Approximately 0.15% of all transactions contain sausage, yogurt, and whole milk together.
- **Confidence (25.58%):** Among transactions containing sausage and yogurt, 25.58% also contain whole milk.
- **Lift (1.62):** Customers purchasing sausage and yogurt are approximately 1.62 times as likely to purchase whole milk compared with its baseline purchase probability.

Another notable association rule highlighted in the project is:

**Whole milk + Yogurt → Sausage**

This rule has a lift of **2.18**, indicating a stronger positive association between the product combination and sausage.

**💡 Key Insight:**

Whole milk appears repeatedly in different product combinations, making it a potential complementary product for cross-selling and bundling strategies.

However, association metrics should be interpreted together. A high lift does not necessarily indicate high transaction frequency, so support should also be considered when prioritizing business opportunities.

## 💼 Business Recommendations

Based on the analytical findings, the following strategies are recommended:

### 📦 1. Inventory Optimization
- Prioritize whole milk inventory due to its highest transaction support.
- Monitor stock availability for other vegetables and rolls/buns.
- Reduce the risk of stockouts for frequently purchased products.

### 🛒 2. Cross-Selling Strategy
- Recommend whole milk to customers purchasing sausage and yogurt.
- Use frequently occurring product combinations to create targeted product recommendations.
- Encourage customers to purchase complementary products in a single transaction.

### 🏪 3. Strategic Product Placement
- Experiment with placing complementary products closer together.
- Consider testing the placement of whole milk near products such as yogurt and sausage.
- Evaluate whether product proximity influences additional purchases.

### 🎁 4. Product Bundling & Promotions
- Create promotional bundles using products that frequently appear together.
- Test special bundle pricing to encourage customers to purchase multiple products.
- Compare bundle performance against individual product sales before implementing the strategy on a larger scale.

### 📈 5. Performance Measurement
Monitor the following KPIs to evaluate the effectiveness of implemented strategies:

- Average Basket Size
- Average Basket Value
- Units per Transaction
- Product Sales Growth
- Bundle Conversion Rate

These metrics can help determine whether cross-selling and bundling strategies successfully increase customer purchases and transaction value.

## 📊 Tableau Dashboard

The interactive dashboard summarizes the key findings of the Market Basket Analysis project.

**Dashboard Highlights:**
- 📌 Total Transactions
- 🛒 Average Basket Size
- 🏷️ Unique Products
- 📊 Top 10 Most Purchased Items
- 🔗 Top 10 Item Combinations by Confidence
- 💡 Top Association Rules for Cross-Selling and Bundling

<!-- Add your Tableau dashboard screenshot here -->
<!-- Example: ![Market Basket Analysis Dashboard](images/dashboard.png) -->

## 📁 Repository Structure

```text
Market-Basket-Analysis/
│
├── 📓 MARKET_BASKET_ANALYSIS.ipynb
├── 📊 market basket analysis tableau.twbx
├── 📄 Market Basket Analysis.pdf
└── 📄 README.md
```

## 🚀 How to Run This Project

Follow these steps to explore and reproduce the analysis:

**1. Clone the repository**

```bash
git clone https://github.com/your-username/market-basket-analysis.git
```

**2. Navigate to the project directory**

```bash
cd market-basket-analysis
```

**3. Install the required libraries**

```bash
pip install pandas numpy matplotlib seaborn scipy mlxtend jupyter
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

**5. Open the notebook**

Open `MARKET_BASKET_ANALYSIS.ipynb` and run the cells sequentially.

**6. Explore the Tableau Dashboard**

Open the `.twbx` file using Tableau Desktop or Tableau Reader.

## 🎓 Key Takeaways

This project demonstrates how transaction-level data can be transformed into meaningful business insights using Market Basket Analysis.

The analysis highlights **whole milk** as the most frequently purchased product and identifies several product associations that could support cross-selling and bundling opportunities.

By combining Python-based analysis with Tableau visualization, this project illustrates how data analytics can help retailers better understand customer purchasing behavior and make more informed business decisions.

---

## 👩‍💻 Author

**Adelia Ekarle**

Data Analyst Enthusiast | Informatics Engineering Graduate

📌 Interested in Data Analytics, Business Intelligence, and Data-Driven Decision Making.

---

⭐ If you find this project interesting, feel free to explore the repository!
