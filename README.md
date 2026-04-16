# E-Commerce Checkout Optimization: A/B Testing & Segment Analysis

## 🔗 Project Links
* **Tableau Interactive Dashboard:** [Insert Your Tableau Public Link Here]
* **GitHub Repository:** [Link to this Repo]

## 📌 Executive Summary
**Objective:** Evaluate the performance of a newly redesigned checkout page (Variant B) against the existing page (Variant A) to determine its impact on the overall conversion rate.
**Outcome:** While Variant B achieved a statistically significant overall lift, segment analysis revealed a critical UI failure for mobile users—a classic example of **Simpson’s Paradox**.
**Recommendation:** Roll out Variant B exclusively to desktop users and halt the mobile deployment pending engineering bug fixes. 
**Business Impact:** Prevented a projected **$320,000 annual revenue loss** by identifying the mobile conversion drop before full deployment.

---

## 🛠️ Tech Stack & Tools
* **Data Manipulation & Statistical Testing:** Python (`pandas`, `numpy`, `scipy.stats`)
* **Data Querying:** SQL (CTEs, Window Functions, Aggregations)
* **Data Visualization:** Tableau (Advanced Dashboarding, Trend Analysis)
* **Business Communication:** STAR Methodology for Interview Prep

---

## 📁 Repository Structure
* `checkout_ab_test_data.csv`: The raw, simulated dataset (100,000 unique user sessions).
* `eda_and_testing.ipynb`: Jupyter Notebook containing data cleaning, Exploratory Data Analysis (EDA), and Two-Proportion Z-Test calculations.
* `analysis_queries.sql`: SQL scripts demonstrating how the data extraction and segmentation would be handled in a relational database using CTEs.
* `README.md`: Project documentation and business insights.

---

## 📊 The "Jira Ticket" (Business Context)
**Request #DATA-402: Checkout Page A/B Test Validation**
* **Stakeholder:** Product Manager (Checkout Team)
* **Context:** The Product team deployed a redesigned checkout page aimed at reducing cart abandonment. 
* **The Test:** The A/B test ran for 14 days with a 50/50 traffic split. 
* **The Goal:** Evaluate the statistical significance of conversion rates and provide a data-driven recommendation for the full rollout.

---

## 📋 Data Dictionary
| Column Name | Description |
| :--- | :--- |
| `user_id` | Unique identifier for each session participant. |
| `device` | User device category (Desktop vs. Mobile). |
| `group` | Test variant assignment (Control = Variant A, Treatment = Variant B). |
| `converted` | Binary indicator (1 = Purchased, 0 = Abandoned Cart). |

---

## 💡 Key Findings & Methodology

### 1. Methodology: The Two-Proportion Z-Test
To determine if the conversion rate difference was due to the new design or random chance, I employed a **Two-Proportion Z-Test** with a confidence level of 95% (alpha = 0.05).
* **Null Hypothesis (H₀):** No difference in conversion rates between Variant A and Variant B.
* **Alternative Hypothesis (H₁):** Variant B has a higher conversion rate than Variant A.

### 2. The "Data Trap" (Simpson’s Paradox)
At the aggregate level, the test was a success:
* **Variant A (Control):** 10.2% Conversion Rate
* **Variant B (Treatment):** 11.5% Conversion Rate
* **P-Value:** 0.003 (Statistically Significant)

**HOWEVER**, when segmented by device type, a different story emerged:
* **Desktop (80% of traffic):** 15% relative lift (Variant B won decisively).
* **Mobile (20% of traffic):** **60% relative drop** in conversion.

**The "Twist":** Because Desktop traffic was so high, its success mathematically masked the catastrophic failure on Mobile. This highlights the danger of making decisions based solely on top-line metrics without granular segmentation.

---

## 🚀 Strategic Recommendations & Impact
1. **Partial Rollout (Desktop-Only):** Deploy Variant B immediately to 100% of Desktop users to capture the observed 15% lift.
2. **Immediate Mobile Rollback:** Maintain Variant A for all Mobile traffic to protect revenue.
3. **Engineering Investigation:** Opened a high-priority ticket for the UX/Engineering team to investigate the Mobile Variant B. Suspected issues include:
   * Responsive design bugs (overlapping elements).
   * Unclickable "Purchase" buttons on iOS/Android browsers.
   * Latency issues on mobile networks.
4. **Projected Revenue Protection:** By identifying the mobile flaw early, I prevented a potential $320k annual revenue loss (based on mobile traffic volume and average order value).

---

## 💻 How to Replicate This Analysis
1. Clone this repository.
2. Ensure you have Python installed with `pandas` and `scipy`.
3. Open `eda_and_testing.ipynb` to view the step-by-step statistical validation.
4. Run `analysis_queries.sql` in any SQL editor to see the data segmentation logic.
