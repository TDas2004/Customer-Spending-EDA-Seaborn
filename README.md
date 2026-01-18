# Customer Segmentation & Spending Behavior Analysis (Seaborn EDA)

## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on a customer marketing dataset to understand **customer demographics, purchasing behavior, campaign response, and spending patterns**. The analysis focuses on identifying key drivers of customer value and deriving actionable business insights using **Seaborn and Matplotlib**.

---

## 🎯 Objectives

* Understand customer spending behavior across demographics
* Identify key factors influencing total customer spending
* Analyze the impact of marketing campaigns and complaints
* Compare purchase behavior across different channels
* Support data-driven marketing and retention strategies

---

## 📂 Dataset Description

The dataset contains customer-level information including:

* **Demographics:** Age, Education, Marital Status
* **Income & Recency:** Income, Days since last purchase
* **Purchase Behavior:** Web, Catalog, and Store purchases
* **Marketing Campaigns:** Acceptance of multiple campaigns
* **Customer Feedback:** Complaint indicator

### Feature Engineering

* **Total_Spending:** Sum of spending across all product categories
* **AcceptedCmpOverall:** Total number of campaigns accepted by a customer

---

## 🛠 Tools & Libraries Used

* **Python**
* **Pandas** – data manipulation
* **Seaborn** – statistical data visualization
* **Matplotlib** – plot rendering and customization

---

## 📊 EDA Highlights

The following analyses were performed:

* Distribution analysis of **Income, Age, and Total Spending**
* Relationship analysis between **Age and Total Spending**
* Spending comparison across **Marital Status**
* Purchase behavior comparison across **Web, Catalog, and Store channels**
* Impact of **Website Visits on Purchases**
* Effect of **Marketing Campaign Acceptance on Spending**
* Impact of **Customer Complaints on Total Spending**
* Correlation analysis between key numeric features

---

## 💡 Key Business Insights

* Income is the strongest predictor of total customer spending.
* Customer spending is highly skewed, with a small group contributing disproportionately to revenue.
* Age shows weak correlation with spending and is not a strong predictor of customer value.
* Customers accepting more marketing campaigns tend to have significantly higher spending.
* Complaints are associated with reduced customer spending, indicating dissatisfaction impacts revenue.
* Store purchases dominate buying behavior, followed by web purchases.
* Website visits increase purchases only up to a point, showing diminishing returns beyond that.

---

## ✅ Conclusion

This EDA reveals that **customer value is driven more by income, campaign engagement, and purchasing channels than by basic demographics like age**. Targeted marketing campaigns and effective complaint resolution can significantly improve customer lifetime value. The analysis supports focused strategies for high-income and campaign-responsive customers while highlighting areas for improving customer experience.

---

## ⚠️ Limitations

* Analysis is exploratory and correlation-based; causal relationships cannot be inferred.
* Outliers were retained to reflect real-world customer behavior.

---

## 📁 Project Structure

* `Customer Segmentation & Spending Behavior Analysis.ipynb` – main analysis notebook
* `README.md` – project documentation
* `Cleaned_marketing_data(csv)` – cleaned dataset (if applicable)

---

## 🚀 Future Scope

* Customer segmentation using clustering techniques
* Predictive modeling for customer lifetime value
* Campaign response prediction

---