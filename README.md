## 📖 Project Overview

This project explores **Association Rule Mining (ARM)** — a key data mining technique used to discover interesting relationships or patterns between items in large transactional datasets. The goal is to analyze e-commerce transaction data and identify rules that reveal which products are frequently purchased together.  

The insights from this analysis can be used for:

- Product bundling and promotions
- Cross-selling strategies
- Inventory and stock management
- Marketing campaigns targeting specific customer behaviors

The project uses Python and popular libraries such as `pandas`, `mlxtend`, `matplotlib`, and `seaborn` to perform data cleaning, frequent itemset mining, rule generation, and visualization.

---

## 📂 Dataset

**Dataset Used:** [Online Retail II Dataset](https://archive.ics.uci.edu/ml/datasets/online+retail+ii)  
- **Source:** UCI Machine Learning Repository  
- **Description:** The dataset contains transactions occurring between 01/12/2009 and 09/12/2011 for a UK-based online retail store.  
- **Attributes:**
  - `InvoiceNo`: Unique invoice number for each transaction
  - `StockCode`: Unique code for each product
  - `Description`: Product name
  - `Quantity`: Number of items purchased
  - `InvoiceDate`: Date and time of the transaction
  - `UnitPrice`: Price per unit
  - `CustomerID`: Unique customer identifier
  - `Country`: Country of the customer

**Note:** For this project, only the **top 100 most frequently purchased products** were used to reduce dimensionality and computational load.

---

## 🧹 Data Preparation

1. **Load Dataset**  
   - Read CSV file into a Pandas DataFrame.  

2. **Handle Missing Values**  
   - Remove rows with missing `Description` or `CustomerID`.

3. **Remove Returns & Negative Quantities**  
   - Transactions with negative `Quantity` were removed.

4. **Remove Duplicates**  
   - Remove fully duplicate rows.  
   - Remove duplicate items within the same invoice to ensure a proper basket format.

5. **Filter Top Items**  
   - Keep only the **top 100 most frequently purchased items** to reduce memory usage.

6. **Create Basket Matrix**  
   - Transform transactional data into a **basket format** where each row represents an invoice and each column represents a product.  
   - Values are `1` if the product was purchased in that invoice and `0` otherwise.

---

## 🔍 Frequent Itemset Mining

- Algorithm: **Apriori** (from `mlxtend.frequent_patterns`)  
- Minimum Support Threshold: `0.01` (1% of transactions)  
- Output: Frequent itemsets (groups of products frequently purchased together)  

```python
frequent_itemsets = apriori(basket, min_support=0.01, use_colnames=True)

📊 Association Rules Generation

Generated rules using the association_rules function from mlxtend.

Metrics analyzed:

Support: Proportion of transactions containing the itemset

Confidence: Likelihood of consequent given the antecedent

Lift: Strength of association relative to random occurrence

📈 Visualization

Top Frequent Itemsets by Support

Horizontal bar chart showing the top 10 itemsets with the highest support.

Top Association Rules by Lift

Horizontal bar chart showing rules with the strongest associations.

Top Association Rules by Confidence

Horizontal bar chart highlighting the most reliable rules.

Top Association Rules by Support

Horizontal bar chart displaying rules occurring most frequently.

(Optional) Bubble plot:

Support vs Confidence with bubble size representing Lift for richer insight.

These visuals help to quickly identify the strongest relationships and actionable insights.

📌 Key Insights

Certain products are consistently purchased together — ideal for cross-selling and bundle offers.

Rules with high lift indicate products that are purchased together more often than by random chance.

High support rules represent common buying patterns across the customer base.

High confidence rules highlight predictive associations — if a customer buys item A, they are likely to buy item B.

Example rule interpretation:

Bread → Beer with Lift = 1.25 and Confidence = 0.75

Interpretation: Customers who buy Bread are 1.25 times more likely to buy Beer, and 75% of Bread buyers also purchase Beer.

🛠️ Libraries Used

pandas – Data manipulation

numpy – Numerical operations

mlxtend – Frequent itemset mining & association rules

matplotlib – Visualizations

seaborn – Enhanced plotting

🔗 File Structure

├── online_retail_II.csv       # Dataset
├── association_rule_mining.py # Main Python script
├── README.md                  # This README file
└── visuals/                   # Folder containing generated charts (optional)

📄 References

Online Retail II Dataset – UCI ML Repository

Mlxtend Documentation: https://rasbt.github.io/mlxtend
