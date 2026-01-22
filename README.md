# ESG Risk Analysis Dashboard – S&P 500 (Power BI)

## 📌 Project Overview
This project presents an ESG (Environmental, Social, Governance) Risk Analysis Dashboard built using **Power BI Web**, based on the **S&P 500 ESG Risk Ratings dataset**. The dashboard provides insights into ESG risk exposure across sectors and industries, helping stakeholders understand sustainability risks, controversy impacts, and workforce-related trends among leading U.S. corporations.

This analysis is useful for **ESG analysts, investors, researchers, and policymakers** seeking data-driven sustainability insights.

---

## 📊 Dataset Description
The dataset contains ESG risk ratings for companies listed in the **S&P 500 index**, offering a comprehensive view of corporate sustainability and governance performance.

**Data Source:**  
Kaggle – *S&P 500 ESG Risk Ratings*  
https://www.kaggle.com/datasets/pritish509/s-and-p-500-esg-risk-ratings

---

## 🧾 Dataset Columns
- **Sector** – Broad industry classification  
- **Industry** – Specific industry category  
- **Full-Time Employees** – Total workforce size  
- **Total ESG Risk Score** – Overall ESG risk rating  
- **Environment Risk Score** – Risk associated with environmental factors  
- **Social Risk Score** – Risk related to social responsibility and policies  
- **Governance Risk Score** – Risk linked to corporate governance practices  
- **Controversy Level** – Classification of company controversies  
- **Controversy Score** – Numerical score reflecting controversy impact  
- **ESG Risk Percentile** – ESG risk ranking compared to peers  
- **ESG Risk Level** – Qualitative ESG risk assessment  

---

## 🧠 ESG Risk Score Classification
ESG risk scores are categorized using the following industry-standard ranges:

| ESG Risk Score | Risk Level   | Description |
|----------------|-------------|-------------|
| 0 – 10         | Negligible  | Minimal ESG risks, strong sustainability practices |
| 10 – 20        | Low         | Well-managed ESG risks with limited exposure |
| 20 – 30        | Medium      | Moderate ESG risks requiring attention |
| 30 – 40        | High        | Significant ESG risks with potential financial impact |
| 40+            | Severe      | Major ESG risks affecting operations and reputation |

---

## 📈 Dashboard Features

### 🔹 ESG Risk Overview
**KPI Cards**
- Average Total ESG Risk Score  
- Average Environmental, Social, and Governance Risk Scores  

**Visuals**
- Donut Chart: ESG Risk Level Distribution  
- Bar Chart: Sector-wise Average ESG Risk  
- Line and Stacked Column Chart: ESG Risk Score vs Full-Time Employees
- Pie Chart: Average Risk score by Controversy Level

---

### 🔹 Sector & Industry Analysis
- Sector-wise comparison of ESG risk exposure  
- Identification of high-risk industries  
- Contribution analysis of Environmental, Social, and Governance risks  

---

### 🔹 Controversy & Risk Analysis
- Relationship between Controversy Score and ESG Risk  
- Identification of companies with elevated controversy-driven risk  

---

## 🛠 Tools & Technologies
- **Power BI Service (Web)**
- **Microsoft Excel**
- **DAX (calculated columns for ESG Risk Level)**

---

## 📊 Dashboard Preview
![screenshots]([screenshots/dashboard.png](https://github.com/Ojal7/ESG-Risk-Analysis-PowerBI/blob/main/ESG-Risk-Analysis-PowerBI/screenshots/dashboard.png))

---

## ⚠ Important Note
This dashboard was created using **Power BI Web**, which does not provide a downloadable `.pbix` file. This repository documents the project using the dataset, dashboard visuals, and analysis description.

---

## 📌 Disclaimer
This project uses publicly available data for **academic and analytical purposes only**.
