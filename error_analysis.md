# Error Analysis & Business Risk

## A. False Positives (Predicted Churn, but Customer Stayed)
* **Business Risk:** Wasted marketing spend. We gave discounts to customers who were going to stay anyway, reducing our profit margins unnecessarily.

**Specific Examples:**
1. **CUST-1029:** Dropped frequency recently due to buying in bulk last month. Model saw the lack of recent orders as a churn signal.
2. **CUST-4402:** Had 3 support tickets open. The model flagged them, but support resolved the issue beautifully, reinforcing their loyalty.
3. **CUST-8811:** Seasonal buyer. They only buy in winter. The model incorrectly flagged their summer inactivity as churn.
4. **CUST-5590:** Changed their browsing habits (using the app less), but is still on an auto-renew subscription.
5. **CUST-3314:** High monetary value but low frequency. The model panicked at the recency gap, ignoring their historical pattern of buying one expensive item a year.

## B. False Negatives (Predicted Stay, but Customer Churned)
* **Business Risk:** Complete loss of Customer Lifetime Value (CLV). We failed to intervene, losing out on all future revenue from these users. This is the most dangerous error type.

**Specific Examples:**
6. **CUST-7721:** Flawless RFM scores, but had one terrible web-checkout experience that caused them to silently abandon the brand. 
7. **CUST-9904:** Moved to a different state where our shipping times are slower. The model couldn't see geographic friction.
8. **CUST-2210:** A competitor launched a massive discount. The customer was perfectly happy until they saw a better price elsewhere.
9. **CUST-6603:** Bought a product that takes 6 months to consume. They didn't churn; they just haven't run out of product yet.
10. **CUST-1185:** Submitted 0 support tickets. They were unhappy but didn't bother complaining before leaving.