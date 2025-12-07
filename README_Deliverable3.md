
# Deliverable 3: Classification, Clustering, and Pattern Mining

## Dataset Overview

This deliverable uses the **Supermarket Sales** dataset, which contains transactional data from three supermarket branches, including:
- Branch, City, Customer type (Member vs Normal), Gender
- Product line, Unit price, Quantity
- Tax, Total amount, gross income, Rating
- Date and Time of purchase

The dataset has been cleaned and prepared in earlier deliverables. For this phase, we focus on **predictive modeling**, **customer segmentation**, and **pattern discovery**.

---

## 1. Classification

### Models Implemented
We built and evaluated two classification models to predict **Customer type** (Member vs Normal):

1. **Logistic Regression**
2. **Random Forest Classifier**

Categorical features were one-hot encoded, and the target variable `Customer type` was encoded as a binary label.

### Hyperparameter Tuning
We performed **GridSearchCV** hyperparameter tuning on the Random Forest model, tuning:
- `n_estimators`
- `max_depth`
- `min_samples_split`

The model was optimized using **F1-score** (to balance precision and recall). The tuned Random Forest achieved improved performance over the baseline configuration and generally outperformed Logistic Regression in terms of:
- **Accuracy**
- **F1-score**
- **ROC-AUC**

### Evaluation Metrics
For the classification task, we computed and visualized:
- **Confusion Matrix** (for Random Forest)
- **ROC Curves** (Logistic Regression vs Random Forest)
- **Accuracy and F1-score** for each classifier
- Detailed **classification report** (precision, recall, F1)

**Key Insight**  
Customer type can be predicted with relatively high performance using transactional features (e.g., Total amount, Product line, Branch, Payment type), suggesting that membership behavior is reflected in purchase patterns.

---

## 2. Clustering

### Method
We applied **K-Means clustering** to standardized numerical features such as:
- `Unit price`, `Quantity`, `Tax 5%`, `Total`
- `gross income`, `Rating`
- Time-based features like `Hour` and `Month`

We:
- Used the **elbow method** to select a reasonable number of clusters (e.g., k = 3)
- Standardized features using `StandardScaler`
- Visualized clusters using a 2D **PCA projection**

### Interpretation
The clusters can be interpreted as different **transaction/customer segments**, such as:
- High-spend, high-rating transactions
- Medium-spend regular purchases
- Lower-spend or low-quantity purchases

These clusters can help with **customer segmentation**, tailored marketing strategies, and understanding different spending behaviors.

---

## 3. Association Rule Mining

### Approach
We applied **Apriori** to discover association rules among attribute-value pairs. Each transaction was represented as a set of items including:
- `Branch`, `City`, `Customer type`, `Gender`
- `Product line`, `Payment`
- Binned `Total` (Low/Medium/High)
- Binned `Rating` (Low/Medium/High)

We:
- Used one-hot encoding to create a transactional matrix
- Generated frequent itemsets with a minimum support threshold (e.g., 5%)
- Derived association rules based on **lift**, **confidence**, and **support**

### Insights
Rules may reveal patterns like:
- Certain **product lines** being more popular with **Members** vs **Normal** customers
- Preference of specific **payment methods** (e.g., credit card or e-wallet) in certain branches or product lines
- Relationships between **high total purchases** and **customer type** or **product category**

These insights can support:
- **Cross-selling strategies**
- **Targeted promotions**
- Inventory and marketing decisions for specific branches

---

## 4. Practical Relevance & Real-World Applications

The findings in this deliverable have several practical implications for supermarket management:

- **Membership Targeting:**  
  Predictive models for `Customer type` help identify which customers exhibit member-like purchasing patterns and may be good candidates for loyalty programs.

- **Customer Segmentation:**  
  Clustering reveals distinct groups of customers/transactions, which can be used for segmented promotions, personalized offers, and store layouts aligned with behavior patterns.

- **Product & Promotion Design:**  
  Association rules highlight which product lines, payment methods, and customer attributes commonly occur together. These patterns can guide bundle offers, promotions, and in-store recommendations.

---

## 5. Challenges and How They Were Addressed

Some challenges encountered include:

1. **Feature Selection and Encoding**  
   - Deciding which features to include in classification vs clustering.  
   - Solution: Used domain intuition (e.g., price, quantity, total, and product line) and experimented with combinations. Categorical features were one-hot encoded, and numeric features were scaled for clustering.

2. **Choosing the Number of Clusters (k)**  
   - The elbow point can sometimes be ambiguous.  
   - Solution: Combined the elbow method with qualitative inspection of cluster characteristics (e.g., average Total and Rating per cluster) to choose a reasonable k.

3. **Interpreting Association Rules**  
   - Many rules can be generated, not all of which are meaningful.  
   - Solution: Focused on rules with higher support, confidence, and lift, and selected those that made intuitive business sense for discussion in the README and final report.

---

## 6. Repository Contents

- `Deliverable3_supermarket_sales.ipynb`  
  - Full implementation of classification, clustering, and association rule mining  
  - Hyperparameter tuning setup and results  
  - Visualizations for model performance and cluster/association patterns  

- `README.md` (this file)  
  - Summary of methods, findings, practical relevance, and challenges  
