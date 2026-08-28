# 📊 Strategic E-Commerce Revenue & Customer Behavior Analysis

## 📌 Executive Summary
This project demonstrates a complete **Data Analytics Workflow**, transforming 5,000+ rows of unstructured transactional data into a "Single Source of Truth." By identifying revenue leakage and optimizing product categories, this analysis provides actionable insights for quarterly performance reviews.

---

## 🔍 The Challenge: Messy Data
In a real-world scenario, data is never clean. To simulate this, I worked with a dataset containing a 15% error rate, including duplicate records, inconsistent naming, and invalid numerical values.

### 1. Raw Data (The Starting Point)
The initial dataset was unstructured with several quality issues that would lead to inaccurate reporting if not addressed.

<p align="center">
  <img src="https://raw.githubusercontent.com/davidandreifornis-lgtm/E-commerce-Sales-Performance-Project/main/Raw%20Data.jfif" width="800" alt="Raw Dataset Screenshot">
</p>

---

## 🧹 Data Sanitization & ETL Process (Excel)
I performed an ETL (Extract, Transform, Load) process using **Advanced Excel** to ensure 100% data integrity.

### Cleaning Documentation & Logs
Documentation is key for reproducibility. I tracked every transformation to ensure the data audit trail was clear.

<p align="center">
  <img src="https://raw.githubusercontent.com/davidandreifornis-lgtm/E-commerce-Sales-Performance-Project/main/Cleaning%20Logs.jfif" width="800" alt="Data Cleaning Logs">
</p>

**Key Tasks Performed:**
*   **Deduplication:** Removed 200+ duplicate Transaction IDs.
*   **Standardization:** Unified categorical values (e.g., fixing "electrnics" to "Electronics").
*   **Numerical Validation:** Audited "Total Amount" calculations to ensure pricing accuracy.
*   **Data Integrity:** Standardized Date formats and validated email structures using Flash Fill and logical formulas.

### The Cleaned Dataset
The final output is a high-fidelity dataset ready for high-level Business Intelligence tools.

<p align="center">
  <img src="https://raw.githubusercontent.com/davidandreifornis-lgtm/E-commerce-Sales-Performance-Project/main/Cleaned%20Data.jfif" width="800" alt="Cleaned Dataset Preview">
</p>

---

## 📈 Interactive Tableau Dashboard
The final step was translating the cleaned data into a visual story. I built a dashboard focusing on **Executive KPIs** and **Product Performance**.

<p align="center">
  <img src="https://raw.githubusercontent.com/davidandreifornis-lgtm/E-commerce-Sales-Performance-Project/main/Dashboard.jfif" width="900" alt="Final Tableau Dashboard">
</p>

### Dashboard Architecture:
*   **Executive KPIs:** Real-time visibility into Total Revenue and Profit Margins.
*   **Category Analysis:** Comparative view to identify high-volume vs. high-profit sectors.
*   **Product Velocity:** Identifying the Top 5 Products driving the core of the business.

---

## 💡 Business Insights & Recommendations
*   **Inventory Optimization:** 40% of revenue is concentrated in the top 5% of products. **Recommendation:** Prioritize safety stock for these high-velocity items.
*   **Margin Protection:** While "Home Decor" has high volume, shipping costs are eroding profits. **Recommendation:** Review shipping thresholds for bulky items.
*   **Marketing Focus:** Email marketing shows a 12% higher repeat customer rate. **Recommendation:** Reallocate 10% of the budget toward email retargeting.

---

## 🛠 Technical Stack & Skills
*   **Excel:** Data Wrangling, Pivot Tables, Deduplication, Logical Functions.
*   **Tableau:** Data Visualization, Interactive Filtering, KPI Design.
*   **Analytics:** ETL Processes, Business Storytelling, Trend Analysis.

---

## 👨‍💻 Author
**David Andrei Fornis**  
*BS Information Technology*
