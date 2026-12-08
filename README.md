# Telco-Customer-Churn

### Table of content
- [Project overview](#Project-overview)
- [Data sources](#Data-sources)
- [Tools](#Tools)
- [Data cleaning](#Data-cleaning)
- [Exploratory Data Analysis](#Exploratory-Data-Analysis)
- [Insights](#Insights) 
- [Recommendations](#Recommendations)

## Project overview
This dataset contains customer-level records from a telecommunications company. It tracks a fictional telecommunications company's customer profiles to analyze retention and predict churn. Each row represents a single customer with service usage, contract details, billing information, and a binary churn label. The data is structured to track operational, financial, and behavioral health metrics. 

## Data sources
- Project Jupyter notebook
  
## Tools
- excel
- python
- pandas
- matplotlib
- plotly express
- Numpy
- seaborn

## Data cleaning
1. Cleaning columns
2. Count missing value in each column
3. Removing duplicate
4. Change data type of "monthly_charges from object to float
5. Outlier detection

## Exploratory Data Analysis
### a. Customer Retention & Churn Dynamics
1. What percentage of customers that left the company within the last month?
2. How do demographics impact a subscriber's tendency to switch providers?
3. Do new customers churn at a higher rate than long-term subscribers?
4. How much higher is the churn velocity for customers on Month-to-month contracts compared to One-year or Two-year agreements?
5. Compared to Two-year agreements: Month-to-month churn.
6. Compared to One-year agreements with Month-to-month contract.

### b. Services & Product Performance
1. Do subscribers who sign up for add-ons like Online Security, Tech Support, or Online Backup stay longer?
2. Is there a high churn rate among customers who only have Fiber Optic internet versus DSL?
3. Do customers using Streaming TV or Streaming Movies demonstrate higher brand loyalty? 

### c. Financial Impact & Contract Optimization
1. What is the total revenue lost from monthly charges due to departing customers?
2. Are customers using paperless billing or electronic checks more prone to leaving than those on automatic credit card payments?
3. How significantly does a one-year or two-year contract reduce churn compared to a month-to-month plan?
   
## Insights

1. Customer Churn Rate by Contract Type

- Finding: Month-to-month contracts have the highest churn rate at 28.0%, followed by One-year contracts at 25.5%, and Two-year contracts at 22.1%.
- Insight: Longer commitment periods visibly reduce attrition, though the drop-off between contract tiers here is relatively gradual (a 5.9 percentage point spread from shortest to longest).
- Data/Chart Note: Notice that the churn rates across all three tiers are unusually compressed around ~22%–28% (in standard Telco datasets, month-to-month churn is typically much higher than two-year churn). Double-check your aggregation logic (e.g., whether you are plotting mean() of a binary churn flag vs. mean() of tenure or monthly charges) to ensure this reflects true churn rates.

2. Customer Churn Explodes for Fresh Subscribers

- Finding: The line chart shows significant volatility in the early months of tenure (0 to ~25 months), peaking sharply around month 19 (value ~41) before stabilizing into a lower, narrower band between months 25 and 70.
- Insight: Subscribers are most vulnerable during their first two years. Once a customer passes the ~24-month mark, retention behavior becomes much more predictable and less prone to sudden spikes.
- Data/Chart Note: The x-axis appears to represent tenure (months), while the y-axis values hover around 16–41. Verify whether the y-axis is plotting a percentage churn rate or an average metric (like average monthly charges of churned users), as the y-axis lacks a label.

3. Impact of Demographics on Subscriber Churn

- Finding: Across both demographic categories (0 and 1 on the x-axis), the "No" group consistently shows a significantly higher metric (29.6 and 32.64) than the "Yes" group (16.05 and 19.78).
- Insight: Customers lacking the "Yes" attribute (such as having a Partner, Dependents, or a specific add-on/demographic flag) exhibit nearly double the churn/metric value of those who have it. Additionally, Category 1 (likely SeniorCitizen = 1) shows slightly elevated numbers across both "No" and "Yes" segments compared to Category 0.
- Data/Chart Note: The x-axis (0 and 1) and the legend (No and Yes) are currently unlabelled regarding which specific demographic columns they represent. Adding explicit axis titles (e.g., Senior Citizen Status and Has Partner/Dependents) will make this chart immediately readable for stakeholders.

  -
1. Contract Type & Attrition Risk

The top-right chart (Customer Churn Rate by Contract Type) shows a clear inverse relationship between contract commitment and churn:
- Month-to-month contracts experience the highest attrition at 28.0%.
- One-year contracts reduce churn slightly to 25.5%.
- Two-year contracts offer the strongest retention, lowering churn to 22.1%.
KPI Takeaway: Moving subscribers from month-to-month plans to annual or two-year agreements yields a 2.5 to 5.9 percentage point reduction in churn, though the drop is unusually flat compared to standard industry benchmarks (where month-to-month churn is typically significantly higher than multi-year contracts).

2. Demographic & Household Impact

The top-left chart (Impact of Demographics on Subscriber Churn) tracks a metric across binary categories (0 vs. 1 on the x-axis, and No vs. Yes in the legend—typically representing attributes like SeniorCitizen and Partner or Dependents):
- Group 0 ("No" vs. "Yes"): Values drop sharply from 29.6 (No) to 16.05 (Yes).
- Group 1 ("No" vs. "Yes"): Values follow the same pattern, dropping from 32.64 (No) to 19.78 (Yes).
- KPI Takeaway: Subscribers in the "No" category consistently show roughly 1.6x to 1.8x higher values than those in the "Yes" category. If the y-axis represents churn rate (%), customers without partners/dependents (No) and senior citizens (1) represent your highest-risk demographic segments.

3. Early-Tenure Volatility

The bottom chart (Customer Churn Explodes for Fresh Subscribers) plots a metric across a 0 to 72 scale (standard monthly tenure in telecom datasets):
- Early Spike (Months 1–20): The metric surges rapidly from 18 at month 0 to a peak of 41 around month 19, exhibiting extreme volatility between 21 and 41.
- Mid-to-Late Stabilization (Months 20–72): After month 20, the trend line gradually settles into a lower band, mostly fluctuating between 16 and 34, ending around 22 at month 72.
- KPI Takeaway: While the title states churn "explodes for fresh subscribers," the data actually shows a delayed spike peaking around months 15–20 rather than immediate month-1 drop-off, suggesting a critical post-onboarding or promotional-period expiration window.

Data Visualization & Metric Anomalies to Fix

Before presenting these KPIs to stakeholders, note three structural issues in the chart's current aggregation:
1. Unlabeled Axes & Units: The top-left and bottom charts lack y-axis percentage signs and x-axis labels (e.g., Tenure in Months, Senior Citizen), making it unclear whether the numbers represent churn percentages or average monthly charges.
2. Chart-Title Mismatch (Bottom): The title claims churn explodes for fresh subscribers, which normally corresponds to a downward-sloping curve starting high at tenure 0–5. Because this line starts low (18), spikes at 20 (41), and remains noisy throughout, verify that the y-axis is plotting Churn Rate (%) rather than Average Monthly Charges ($) or raw churn counts.
3. Flat Contract Spread (Top-Right): In standard telecom benchmarks (including the IBM Telco dataset), month-to-month churn is typically ~42% while two-year churn is ~3%. A narrow spread of 28.0% vs. 22.1% suggests the underlying data may be filtered, sampled, or aggregated using a different denominator (such as share of total churn rather than segment churn rate).


<img width="900" height="800" alt="cust_retern" src="https://github.com/user-attachments/assets/fffa2601-8c21-4ac9-b01d-50b484fae0e1" />





 Core Insights & Analytical Takeaways

• Utility add-ons create high switching costs. Customers subscribed to utility services (online_backup, online_security, tech_support) maintain an average tenure of ~45 months, compared to ~24–26 months for non-subscribers. Once customers integrate security and backup tools into their workflow, they are far less likely to leave.
• Entertainment add-ons do not drive loyalty. Retention rates for streaming_tv (73.51%) and streaming_movies (73.10%) are nearly identical to those of non-subscribers (73.17% and 73.57%). Bundling streaming services increases average revenue per user (ARPU), but it does not stop customers from churning.
• Electronic checks carry the highest friction. Among payment preferences, Electronic check shows the highest red-bar value (31.1) and the largest gap between groups (4.3 points), flagging it as a key risk area compared to automated methods like Credit card (26.3 vs. 25.6).

<img width="1000" height="800" alt="servi_produ" src="https://github.com/user-attachments/assets/5e7ffe5f-fbb7-48c2-8c95-791ef53fb0c7" />

• Primary Attrition Driver. Electronic check accounts for the highest churn across both billing preferences (31.1% and 26.8%), outpacing the overall segment average by +2.9 percentage points.
• Billing Preference Buffer. Opting into "Yes" (blue) reduces churn across all four payment channels by an average of 2.1 percentage points, with the strongest protective effect appearing in Electronic check (-4.3 pts) and Bank transfer (-2.8 pts).
• Automated Payment Stability. Bank transfer combined with the "Yes" billing preference represents the most stable cohort at 23.1% churn—an 8.0 percentage point improvement over the highest-risk segment (Electronic check / No).
• Minimal Variance in Card & Mail. Credit card and Mailed check show almost no sensitivity to billing preference, with a spread of just 0.7 percentage points between "No" and "Yes" cohorts.

<img width="1000" height="500" alt="finac_impac" src="https://github.com/user-attachments/assets/c8ceae9e-97a6-47c3-9308-b64e7f14d548" />



1. Overall churn rate: 26.54% (1,869 churned customers)
2. Customers in their first 19th months have the highest churn rate: 41.09%
3. Month-to-Month contracts have the highest churn rate at approximately 28.0%
4. Fiber Optic customers have the highest churn rate at approximately 27.78%
5. Mailed Check customers have a lower churn rate than customers using Credit Card, Bank transfer or electric check

| **Total Customers:** 7043 |
| --- |
| **Churned Customers:** 1869 |
| **Baseline Churn Rate:** 26.54% |


<img width="938" height="500" alt="%last_month" src="https://github.com/user-attachments/assets/4003c2e3-2847-4184-8213-e7d39f6e83c5" />


Churn Rate by Demographics 

| churn | senior_citizen | dependents |Churn Rate (%) |
| :--- | :---: | :---: | ---: |
|0  |  0    |  No     |  29.60 |
|1  |  0    |  Yes    |  16.05 |
|2  | 1     |  No     |  32.64 |
|3  | 1     |  Yes    |  19.78 |




<img width="900" height="800" alt="sub_1" src="https://github.com/user-attachments/assets/66542262-45ef-49fc-b82b-d987f1e574fd" />


### Services & Product Performance

<img width="1000" height="800" alt="sub_2" src="https://github.com/user-attachments/assets/526f048d-7fed-4611-8474-5f8a5a74f283" />


### Financial Impact & Contract Optimization
<img width="900" height="900" alt="sub_3" src="https://github.com/user-attachments/assets/0f70f9e5-19e6-4f22-8a95-989993c513df" />


## Recommendations

1. Customer Churn Rate by Contract Type
  
1. Fix Ambiguous Labels: Add explicit x-axis and y-axis titles to the Demographics and Tenure charts, and replace binary 0/1 ticks with human-readable labels (e.g., Non-Senior vs. Senior).
2. Smooth the Tenure Trend: Apply a rolling average (e.g., 3-month or 6-month moving average) or group tenure into cohorts (0–6 mos, 6–12 mos, 1–2 yrs, 2+ yrs) to reduce the visual noise in the bottom chart and highlight the macro trend.
3. Target Early-Tenure Month-to-Month Users: Focus retention campaigns (such as discounted annual contract upgrades or onboarding check-ins) on month-to-month subscribers within their first 20 months, especially those in the "No" demographic segment.


2. Strategic Recommendations

1. Bundle Tech Add-ons into Onboarding:
	• Since Online Security, Tech Support, and Online Backup nearly double customer lifespan, offer a free 3-to-6-month trial of these services to new subscribers or bundle them into base tiers to lock in early stickiness.
2. Reposition Streaming Services as Acquisition Perks, Not Retention Tools:
	• Because Streaming TV and Streaming Movies have flat retention rates (~73%), avoid spending retention budgets discounting them for at-risk customers. Instead, use them as top-of-funnel acquisition incentives or pair them with high-retention tech add-ons.
3. Audit the Electronic Check Segment:
	• Electronic check users historically carry the highest churn risk in this dataset. Investigate friction points in the manual e-check billing flow and incentivize customers to switch to auto-pay (Bank Transfer or Credit Card) via small monthly bill credits.


3. Financial Impact & Contract Optimization"

1. Incentivize Payment Migration. Target Electronic check users—especially the 31.1% "No" cohort—with small billing credits or loyalty perks to transition them toward automated Bank transfer or Credit card setups.
2. Drive "Yes" Billing Enrollment. Implement a default opt-in flow during onboarding and renewal to capture the 2.1 percentage point average retention lift seen in the blue cohort.
3. Prioritize High-MRR At-Risk Accounts. Cross-reference the Electronic check segment against the $121k in departed Monthly Recurring Revenue (shown in the adjacent chart) to focus retention outreach on high-value accounts first.



1. Improve onboarding and retention activity during the first six months.
2. Encourage eligible Month-to-Month customers to move to longer contracts.
3. Investigate Fiber Optic pricing, service quality, and support experience.
4. Strengthen device offers, data plans, and competitor-focused retention campaigns.
5. Improve customer-support interactions through service training.
