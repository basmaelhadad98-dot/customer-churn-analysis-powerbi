# 📊 Customer Churn Analysis Dashboard.

## 📌 Executive Summary & Project Overview
This project delivers a comprehensive **Customer Churn Analysis Dashboard** built in Power BI to investigate the key drivers behind customer attrition, quantify the resulting financial loss, and provide actionable business recommendations to enhance customer retention. 

By structuring the analytical flow from high-level operational metrics down to root-cause granularity, the dashboard empowers decision-makers to identify at-risk customer segments and formulate data-driven interventions.

---

## Dashboard Overview
<img width="906" height="592" alt="Screenshot 2026-07-31 104223" src="https://github.com/user-attachments/assets/19ff4c34-c710-49df-a7b1-5eada9c89aef" />


---

## 📈 Key Performance Indicators (KPIs)

The top section of the dashboard establishes the foundational metrics through dynamic KPI Cards and Visual Gauges:

* **Total Charges:** **$7.25M** — The overall financial volume generated across the customer base.
* **Average Monthly Charge:** **$31.03** — The baseline revenue generated per customer on a monthly basis.
* **Number of Customers:** **6,687** — Total active and past customer base analyzed.
* **Churned Customers:** **1,796** — Total number of lost customers.
* **Churn Rate (Gauge Chart):** **26.86%** — The core operational metric benchmarked to track overall business health.

---

## 📐 Data Architecture & DAX Measures

To ensure dynamic responsiveness across all visuals and filters, all core metrics were constructed using custom DAX measures:

* **Total Charges:**
  ```dax
  Total Charges = SUM(Customer[TotalCharges])
  ```
* **Average Monthly Charge:**
  ```dax
  Average Monthly Charge = AVERAGE(Customer[MonthlyCharges])
  ```
* **Number of Customers:**
  ```dax
  Number of Customers = COUNTROWS(Customer)
  ```
* **Churned Customers:**
  ```dax
  Churned Customers = CALCULATE(COUNTROWS(Customer), Customer[ChurnStatus] = "Yes")
  ```
* **Churn Rate:**
  ```dax
  Churn Rate = DIVIDE([Churned Customers], [Number of Customers], 0)
  ```

---

## 🎯 Key Analytical Insights & Findings

### 1. Tenure & Account Length Relationship (Data Binning)
* Subscription length was transformed into **12-month tenure bins** (0–12, 13–24, 25–36, 37+ months).
* Analysis reveals a strong **inverse relationship** between tenure and churn rate:
  * **Highest Churn Rate (Peak Risk):** Occurs within the first **0–12 months** of subscription.
  * **Loyalty Trend:** Churn rate steadily decreases as account length increases, proving that long-term customers demonstrate significantly higher loyalty.

### 2. Service Quality & Support Call Alarm
* Analyzing `Churn Rate by Customer Service Calls` reveals a critical operational bottleneck:
  * **0–2 Calls:** Low to moderate churn rate.
  * **3+ Calls:** Churn rate spikes dramatically, reaching **100% churn** at 5 customer service calls. Multiple support calls serve as a direct leading indicator of customer loss.

### 3. Root Cause Analysis (Top Churn Reasons)
* A horizontal Bar Chart identifies the highest-voted reasons for customer departure:
  1. **Competitor Offers:** Competitor made better offers (303 customers) and had better devices (297 customers).
  2. **Customer Service Attitude:** Support staff attitude was ranked as a top operational driver of churn (203 customers).
  3. **Pricing & Network Reliability:** High prices, network reliability, and product dissatisfaction account for the secondary tier of churn.

### 4. Contract Type Vulnerability
* **Month-to-Month Contracts:** Exhibit the highest rate and total volume of churned customers compared to 1-Year and 2-Year contracts, making short-term contractual agreements the most vulnerable segment.

### 5. Geographic & Regional Impact (Map Chart)
* Utilized a Map Chart where **Bubble Size represents Churn Rate** to pinpoint high-risk geographical regions (such as California - CA).
* Integrated dynamic **Tooltips** showing **Total Charges** and **Churned Customers** upon hovering/clicking a state bubble to immediately evaluate localized financial loss without cluttering the map view.

---

## 🎛️ Interactive Filters (Slicers)

The dashboard includes three dedicated **Slicers** to allow interactive slice-and-dice capability across all visuals:
1. **Gender Slicer:** Filters metrics by male/female customer demographics.
2. **State Slicer:** Enables regional deep-dives (e.g., isolating CA to examine local churn reasons and support issues).
3. **Contract Type Slicer:** Isolates Month-to-Month, 1-Year, or 2-Year contracts to evaluate specific behavioral patterns.

---

## 🎨 UI/UX & Design Strategy

* **Built-in Accessible Theme:** Utilized Power BI’s native accessible color themes to strictly adhere to high-contrast and visual readability standards (WCAG guidelines).
* **Efficiency & Visual Clarity:** Avoided unnecessary external JSON theme files while ensuring seamless readability, color blind accessibility, and an executive-ready look.

---

## 💡 Strategic Recommendations

1. **Early Tenure Onboarding:** Deploy dedicated retention offers and proactive check-ins within the first 12 months of customer acquisition.
2. **Automated "3-Call Alarm" Protocol:** Implement an automated system trigger when a customer reaches 3 support interactions to escalate the issue to a specialized retention team.
3. **Contract Conversion Incentives:** Design promotional campaigns encouraging Month-to-Month subscribers to transition into 1-Year or 2-Year contracts.
4. **Targeted Regional Action:** Address competitive pressure in high-churn states (like CA) with localized price matching and improved support training.

---

## 📁 Project Structure

```text
├── data/
│   └── Customer_Churn_Data.csv      # Raw dataset containing demographic, contract, and support data
├── pbix/
│   └── Customer_Churn_Analysis.pbix  # Main Power BI dashboard file
├── screenshots/
│   └── dashboard_overview.png       # Dashboard visual presentation
└── README.md                        # Complete project documentation
```
README.md
جارٍ عرض "README.md".
