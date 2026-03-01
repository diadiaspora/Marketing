# 📊 Marketing Data Science Project  
## Customer Behavior & Marketing Mix Analysis  

---

## 📌 Project Overview  

This project analyzes customer behavior using the **Four Ps of Marketing framework (Product, Price, Place, Promotion)** to understand the key factors influencing customer acquisition, spending behavior, and campaign effectiveness.

The goal is to apply **Exploratory Data Analysis (EDA)** and **hypothesis testing** to generate actionable business insights that support strategic marketing decisions.

---

## 🎯 Problem Statement  

Marketing mix is a foundational concept in marketing strategy centered around:

- **Product**
- **Price**
- **Place**
- **Promotion**

As a data scientist, the objective is to analyze structured customer data to:

- Identify drivers of customer spending  
- Understand channel preferences  
- Evaluate campaign effectiveness  
- Detect behavioral patterns across customer segments  

---

## 📂 Dataset Description  

The dataset is structured according to the Four Ps:

### 🛍 Product  
Spending across categories:
- Wines  
- Fruits  
- Meat  
- Fish  
- Sweets  
- Gold Products  

These variables capture customer product preferences and revenue contribution.

---

### 💰 Price  
- Income  
- Deal purchases  

These variables reflect purchasing power and price sensitivity.

---

### 🏬 Place  
- Store purchases  
- Web purchases  
- Catalog purchases  
- Web visits  

These variables indicate channel preference and purchasing behavior.

---

### 📢 Promotion  
- Campaign acceptance  
- Recency  
- Complaints  

These measure marketing engagement and customer satisfaction.

---

### 👥 Demographics  
- Age  
- Education  
- Marital status  
- Country  
- Children at home  

Demographics support segmentation and personalized targeting strategies.

---

## 🛠 Project Workflow  

### 1️⃣ Data Cleaning & Preparation  

- Verified correct import of `Dt_Customer` and `Income`  
- Handled missing income values using imputation based on:
  - Education level  
  - Marital status  
- Cleaned inconsistent education and marital categories  
- Created new variables:
  - **Age**
  - **Total Children**
  - **Total Spending**
  - **Total Purchases**

---

### 2️⃣ Exploratory Data Analysis  

- Generated histograms and boxplots to analyze distributions  
- Identified and treated outliers  
- Applied:
  - Ordinal encoding  
  - One-hot encoding  
- Built correlation heatmap to examine relationships  

---

### 3️⃣ Hypothesis Testing  

The following hypotheses were tested:

1. Older individuals prefer in-store shopping over digital channels.  
2. Customers with children prefer online shopping due to convenience.  
3. Physical store sales may be cannibalized by alternative channels.  
4. The United States significantly outperforms other countries in total purchase volume.  

Statistical methods included:
- Independent t-tests  
- Correlation analysis  
- Group comparisons  

---

## 📈 Key Analytical Questions  

The project answers the following business-driven questions:

- Which products generate the highest and lowest revenue?  
- Is there a relationship between age and campaign acceptance?  
- Which country had the highest acceptance rate in the last campaign?  
- Is there a pattern between number of children and total spending?  
- What is the educational profile of customers who filed complaints?  

---

## 📊 Business Insights Generated  

This analysis provides insights into:

- High-value customer segments  
- Channel performance and purchase drivers  
- Campaign effectiveness by demographic group  
- Product revenue concentration  
- Customer satisfaction trends  

These findings support:

- Targeted marketing strategies  
- Channel optimization  
- Campaign personalization  
- Revenue growth initiatives  

---

## 🚀 Tools & Technologies  

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- SciPy  

---

## 💼 Portfolio Value  

This project demonstrates:

- Data cleaning and preprocessing  
- Feature engineering  
- Statistical hypothesis testing  
- Business-oriented interpretation of results  
- Marketing strategy alignment with data insights  

It reflects the practical application of data science techniques to solve real-world marketing problems using structured customer data.
