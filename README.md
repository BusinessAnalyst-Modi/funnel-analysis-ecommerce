
# E-Commerce Customer Conversion & Funnel Analysis

An end-to-end exploratory and conversion funnel analysis built with **Python (Pandas)** and **Plotly** to diagnose customer drop-off bottlenecks, evaluate subscription engagement, and uncover revenue optimization opportunities across an e-commerce pipeline.
 
## Business Objective
E-commerce platforms frequently lose prospective buyers between initial browsing and final checkout. The goal of this project is to:
1. Integrate disparate customer, behavioral, subscription, and transactional records into a unified analytical dataset.
2. Map stage-by-stage user progression across the conversion funnel.
3. Identify high-friction drop-off points and segment conversion performance by customer demographics and subscription tiers.

---

## Dataset Architecture
This analysis consolidates **5 relational CSV tables** into a single customer journey schema:

| File Name | Description | Analytical Role |
| :--- | :--- | :--- |
| `cust_bio.csv` | Customer demographic and profile attributes | Demographic segmentation & cohort grouping |
| `cust_activity.csv` | Clickstream and behavioral interaction logs | Mapping top-of-funnel & mid-funnel touchpoints |
| `cust_sub.csv` | Subscription, membership, and retention status | Evaluating subscriber vs. non-subscriber conversion lift |
| `orders.csv` | Transactional purchase history and order outcomes | Measuring bottom-of-funnel conversion & revenue |
| `sp.csv` | Product/service pricing and sales metadata | Analyzing pricing/channel impact on order completion |

---

## Methodology & Workflow
1. **Data Cleaning & Relational Merging (`Pandas`):**
   - Standardized customer identifiers, handled missing values, and validated timestamps across all five datasets.
   - Executed relational joins (`merge`) linking customer profiles (`cust_bio`) with behavioral logs (`cust_activity`), subscription records (`cust_sub`), pricing metadata (`sp`), and completed transactions (`orders`).
2. **Funnel Stage Engineering:**
   - Defined sequential conversion stages from initial platform activity through subscription/intent milestones to completed orders.
   - Calculated stage-to-stage conversion rates, overall funnel completion rates, and percentage drop-offs at each transition.
3. **Interactive Visual Analytics (`Plotly`):**
   - Built interactive funnel charts to visualize volume attrition across pipeline stages.
   - Created segmented breakdowns comparing conversion efficiency across user cohorts and subscription statuses.

---

## Key Findings *(Update with your exact notebook metrics)*
- **Primary Bottleneck:** The steepest user attrition occurs between **[Stage A]** and **[Stage B]** (**[X%]** drop-off), signaling friction in the mid-to-late decision flow.
- **Subscription Impact:** Active subscribers (`cust_sub`) convert at **[X%]** compared to **[Y%]** for non-subscribers, demonstrating higher purchase intent and retention value.
- **Demographic & Pricing Patterns:** Conversion velocity varies noticeably across **[top segment/tier]**, highlighting opportunities for targeted re-engagement.

---

## Strategic Business Recommendations
- **Reduce Mid-Funnel Friction:** Streamline the transition between high-intent activity and checkout (e.g., simplified cart review, clearer pricing/shipping transparency, or automated cart-abandonment nudges).
- **Incentivize Early Subscription Adoption:** Introduce targeted trial offers or loyalty perks during peak browsing stages, as subscribed users show significantly stronger order completion.
- **Segment-Specific Retargeting:** Deploy personalized follow-up campaigns tailored to high-drop-off demographic segments identified in the cohort breakdown.

---

## Repository Structure
```text
├── 15Oct - Funnel_Analysis_project.ipynb   # Main Jupyter Notebook (EDA, Pandas joins, Plotly visuals)
├── cust_activity.csv                       # Customer behavioral & funnel activity logs
├── cust_bio.csv                            # Customer demographic profiles
├── cust_sub.csv                            # Customer subscription records
├── orders.csv                              # Completed order transactions
├── sp.csv                                  # Pricing / product metadata
└── README.md                               # Project documentation
