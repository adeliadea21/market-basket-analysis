Market Basket Analysis – Grocery Transactions
A data analytics project that explores grocery shopping transactions to identify frequently purchased products and product combinations. The analysis uses Market Basket Analysis and Association Rule Mining to generate insights that can support inventory planning, cross-selling, and product-bundling strategies.
Project Overview
Retailers can use transaction data to understand which products customers buy most often and which products tend to appear together in the same basket. This project analyzes grocery transaction records to discover those patterns and translate them into practical business recommendations.

Main objectives
- Identify the most frequently purchased products.
- Discover product combinations that occur in the same transaction.
- Generate association rules using Support, Confidence, and Lift.
- Recommend opportunities for cross-selling, product placement, and bundling.
- Present the findings in an interactive Tableau dashboard.
Dataset
The dataset contains 38,765 transaction-item records and three columns:
Column	Description
Member_number	Customer/member identifier.
Date	Date of the purchase transaction.
itemDescription	Name of the purchased product.


The data represents grocery purchases recorded at the item level. A customer may have multiple products recorded for the same purchase date.
Tools & Libraries
- Python – data preparation, exploratory analysis, and association rule mining.
- Pandas – data manipulation and aggregation.
- mlxtend – transaction encoding, Apriori, and association rules.
- Matplotlib & Seaborn – data visualization.
- SciPy – statistical utilities used during exploration.
- Tableau – dashboard development and visualization.
- Jupyter Notebook – analysis environment.
Workflow
1. Data understanding – inspect the dataset structure, columns, data types, and values.
2. Data cleaning – convert Date to datetime, check missing values and duplicate records, and remove duplicate rows.
3. Feature engineering – create a TransactionID by combining Member_number and Date, then calculate the number of products in each transaction (basket_size).
4. Transaction preparation – group product records by transaction and transform the baskets into a one-hot encoded format using TransactionEncoder.
5. Frequent itemset mining – apply the Apriori algorithm with a minimum support threshold of 0.1%.
6. Association rule mining – generate rules using a minimum confidence threshold of 10% and evaluate them using Support, Confidence, and Lift.
7. Visualization – build charts and a Tableau dashboard to communicate the results.
Data Preparation Results
- Original records: 38,765 rows.
- Duplicate records identified: 759 rows (1.96%).
- Missing values: none found in the three dataset columns.
- Duplicate records were removed, leaving 38,006 rows.
- Unique products identified: 167.
- Transactions created: 14,963.
- Outliers in basket size were retained because they may represent genuine differences in customer purchasing behavior rather than data errors.
Key Findings
1. Most Purchased Products
The products with the highest transaction support were:
Product	Support
Whole milk	15.79%
Other vegetables	12.21%
Rolls/buns	11.00%
Soda	9.71%
Yogurt	8.59%


Insight: Whole milk is the most frequently purchased product in the dataset. Other vegetables and rolls/buns also appear in a substantial share of transactions.
2. Product Combinations
The most frequent two-product combinations include:
- Other vegetables + whole milk: 1.48% support.
- Rolls/buns + whole milk: 1.40% support.
- Soda + whole milk: 1.16% support.
- Whole milk + yogurt: 1.12% support.
The most frequent three-product itemset is sausage + whole milk + yogurt, with approximately 0.15% support.
3. Association Rules
The analysis generated 130 association rules. One of the strongest confidence results highlighted in the project is:
- Sausage + yogurt → whole milk
- Support: approximately 0.15%
- Confidence: 25.58%
- Lift: 1.62
This means that among transactions containing sausage and yogurt, about 25.58% also contain whole milk. The lift above 1 indicates a positive association compared with the baseline occurrence of whole milk.

The project presentation also highlights whole milk + yogurt → sausage with a lift of 2.18 as a potential bundling relationship. Association metrics should be interpreted together: a high lift does not necessarily mean the combination occurs frequently, so support is important when prioritizing business actions.
Business Recommendations
1. Inventory planning – prioritize the availability of whole milk, and monitor stock levels for other vegetables and rolls/buns because of their relatively high support.
2. Cross-selling – test recommendations for whole milk when customers purchase combinations such as sausage and yogurt.
3. Product placement – experiment with placing related products closer together, then evaluate whether this affects basket size or sales.
4. Product bundling – test promotional bundles involving products that frequently appear together. Compare bundle performance with the products' individual sales before scaling the promotion.
5. Measure results – monitor changes in units per transaction, average basket value, and sales of the promoted products to assess the impact of each strategy.
