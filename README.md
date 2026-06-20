# 🕵️‍♂️ Bank Transaction Fraud Analysis

**A comprehensive behavioral analysis of 1,000,000 bank transactions using Python and SQL to identify high-risk patterns and recommend automated security rules.**

---

## 🎯 Project Objective
The goal of this project was to ingest, clean, and analyze a massive dataset of 1,000,000 synthetic bank transactions. By bridging **Pandas** for memory manipulation and **SQLite** for relational querying, this analysis isolates specific behavioral red flags that indicate credit card fraud.

## 🛠️ Tools & Technologies
* **Language:** Python 3
* **Data Manipulation:** Pandas
* **Database Engine:** SQLite3 (Local DB creation and advanced querying)
* **Data Visualization:** Matplotlib, Seaborn

---

## 📊 Key Business Insights

Through rigorous SQL aggregations and Python visualizations, several critical behavioral patterns were identified against a baseline dataset fraud rate of **5.5%**:

### 1. The "Double-Trigger" Risk
Transactions that are both **International** AND occur immediately after a **PIN Change** carry a **~13% fraud probability** (more than double the baseline risk). 

### 2. The Velocity Tactic (Card Draining)
Fraudsters frequently utilize rapid-fire purchases once a stolen card is verified. Transactions occurring within **6 minutes** (0.1 hours) of a previous transaction saw the fraud rate jump to **10%**.

### 3. The "Failed Attempt" Red Flag
Scammers actively guess credentials. Fraudulent transactions average **0.82 failed attempts** prior to success, compared to just **0.35** for legitimate users.

### 4. High-Risk Merchant Categories
Visual analysis confirmed that highly liquid or untraceable goods are the primary targets. **ATM Withdrawals, Jewelry, and Crypto Exchanges** topped the list of riskiest merchant categories.

### 5. Mythbusting (Null Results)
Two major hypotheses were tested and proven **false** for this dataset, saving the business from implementing ineffective rules:
* **Distance from Home:** Fraudulent transactions happen at the exact same average distance from home (~20km) as legitimate transactions. 
* **Target Account Balance:** Fraudsters are purely opportunistic; they do not selectively target accounts with higher total balances.

---

## 💡 Strategic Business Recommendations
Based on the data, I recommend the security engineering team implement the following automated triggers to reduce revenue loss without impacting the legitimate customer experience:
1. **Immediate Card Freeze:** Automatically freeze cards that trigger the "Double-Flag" (International + Recent PIN Change) until verified by user.
2. **Step-Up Authentication (SMS 2FA):** Require two-factor authentication for rapid consecutive transactions occurring under the 6-minute threshold.
3. **Dynamic Merchant Thresholds:** Lower the automatic-approval financial limits for the top three high-risk merchant categories identified above.

---
*Built as a comprehensive portfolio project demonstrating end-to-end data ingestion, exploratory data analysis (EDA), database engineering, SQL querying, and Python visualization.*
