# E-Commerce Checkout Optimization: A/B Testing & Segment Analysis

## 📌 Executive Summary
**Objective:** Evaluate the performance of a newly redesigned checkout page (Variant B) against the existing page (Variant A) to determine its impact on the overall conversion rate.
**Outcome:** While Variant B achieved a statistically significant overall lift, segment analysis revealed a critical UI failure for mobile users. 
**Recommendation:** Roll out Variant B exclusively to desktop users and halt the mobile deployment pending engineering bug fixes. Projected annualized revenue protection: $320,000.

## 🛠️ Tech Stack & Tools
* **Data Manipulation & Statistical Testing:** Python (`pandas`, `numpy`, `scipy.stats`)
* **Data Querying:** SQL (CTEs, Aggregations)
* **Data Visualization:** Tableau [Link to Interactive Dashboard here]  

## 📁 Repository Structure
* `data_generation.py`: Python script used to simulate the 100,000-row user dataset.
* `checkout_ab_test_data.csv`: The raw, simulated dataset.
* `eda_and_testing.ipynb`: Jupyter Notebook containing data cleaning, Exploratory Data Analysis (EDA), and Two-Proportion Z-Test calculations.
* `analysis_queries.sql`: SQL scripts demonstrating how the data extraction and segmentation would be handled in a relational database.

## 📊 The "Jira Ticket" (Business Context)
**Request #DATA-402**
The Product team deployed a redesigned checkout page aimed at reducing cart abandonment. The A/B test ran for 14 days with a 50/50 traffic split. The data team was tasked with evaluating the statistical significance of the results and providing a rollout recommendation.

## 💡 Key Findings & The "Data Trap"
1. **Overall Win:** A Two-Proportion Z-Test confirmed that Variant B's top-line conversion rate was statistically significantly higher than Variant A's (p-value < 0.05).
2. **Simpson's Paradox (The Mobile Flaw):** Because desktop traffic accounted for 80% of total volume, its massive success mathematically masked a severe failure on mobile.
   * **Desktop:** 15% relative lift in conversions.
   * **Mobile:** 60% relative drop in conversions (indicating a likely responsive design bug).

## 🚀 Strategic Recommendations
1. **Immediate Deployment:** Push Variant B live to 100% of Desktop traffic.
2. **Rollback & Investigate:** Revert Mobile traffic to Variant A. Open an urgent Jira ticket for the Engineering/UX team to investigate unclickable elements or latency issues on the mobile Variant B checkout page.
3. **Re-Test:** Once mobile bugs are patched, launch a new, mobile-exclusive A/B test to validate the fixes before full deployment.