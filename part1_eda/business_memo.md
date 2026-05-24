# Business Memo — Customer Churn Risk Investigation

## Objective

The purpose of this analysis was to identify behavioral patterns associated with customer churn for the D2C personal-care brand.

---

# Key Findings

## 1. Lower-Spending Customers Show Higher Churn Risk

Customers with lower total spending were more likely to churn compared to higher-value customers.

This suggests that customers with weaker purchasing relationships may have lower long-term loyalty.

---

## 2. Declining Web/App Engagement Is Strongly Associated with Churn

Customers who churned had significantly fewer sessions in the last 30 days.

Lower engagement appears to be an early warning sign of churn risk.

---

## 3. Long Periods of Inactivity Increase Churn Probability

Customers with high values for `last_visit_days_ago` showed much higher churn behavior.

This indicates that prolonged inactivity is one of the strongest churn indicators.

---

## 4. Support Interactions May Indicate Customer Friction

Customers with more support tickets showed slightly elevated churn behavior.

Frequent support interactions may indicate unresolved delivery, refund, or product-related issues.

---

## 5. Return Behavior May Signal Dissatisfaction

Customers with higher return rates appeared more likely to churn.

Frequent returns may reflect dissatisfaction with product quality, expectations, or delivery experience.

---

# Business Recommendations

## Immediate Priorities

1. Monitor customers with declining web/app engagement.
2. Re-engage inactive customers before prolonged inactivity occurs.
3. Investigate customers with repeated support complaints or high return behavior.
4. Prioritize retention efforts for high-value customers showing reduced activity.

---

# Suggested Retention Actions

| Risk Signal | Suggested Action |
|---|---|
| Low sessions | Personalized re-engagement campaigns |
| Long inactivity | Reminder emails and offers |
| High support tickets | Proactive customer-support outreach |
| High return rates | Product feedback and service recovery |
| Declining spend | Loyalty or retention incentives |

---

# Conclusion

The exploratory analysis identified several strong behavioral indicators associated with customer churn, especially declining engagement and inactivity.

These findings can help the company design more targeted and cost-effective retention campaigns instead of applying blanket discounts to all customers.

# Churn-Risk Hypotheses

## Hypothesis 1
Customers with lower total spending are more likely to churn.

Evidence:
The "Total Spend vs Churn" chart shows lower spending patterns among churned customers.

---

## Hypothesis 2
Customers with lower web/app engagement are more likely to churn.

Evidence:
Churned customers showed fewer sessions in the last 30 days.

---

## Hypothesis 3
Customers inactive for longer periods are at high churn risk.

Evidence:
Customers with high `last_visit_days_ago` values showed significantly higher churn behavior.

---

## Hypothesis 4
Customers with frequent support interactions are more likely to churn.

Evidence:
Customers with higher ticket counts showed elevated churn behavior.

---

## Hypothesis 5
Customers with higher return rates are more likely to churn.

Evidence:
The return-rate analysis showed increased churn behavior among customers with frequent returns.