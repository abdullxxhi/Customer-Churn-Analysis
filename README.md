# Customer Churn Analysis — Excel

## 📊 Project Overview

A practical customer churn analysis project built in **Microsoft Excel 2025** for a telecommunications company.

The goal was to identify customer churn patterns, statistically test important relationships, and translate the findings into actionable business recommendations.

---

## 🎯 Business Questions

- What is the overall customer churn rate?
- Which customer groups are most likely to churn?
- What factors are associated with churn?
- Is there statistical evidence of a relationship between contract type and churn?
- What should management investigate to improve retention?

---

## 🔎 Analysis Performed

**Data Validation**
- Duplicate and missing-value checks
- Numerical range validation
- Categorical value validation
- Business-logic checks

**Exploratory Analysis**
- Overall churn KPI
- Churn by contract type
- Churn by tenure
- Churn by satisfaction
- Churn by monthly charges
- Churn by support tickets
- Churn by internet service
- Churn by Auto Pay

**Statistical Analysis**
- Chi-Square Test of Independence
- Contract Type vs Customer Churn

---

## 📈 Key Findings

- **Overall churn rate:** 36.4%
- **Highest contract churn:** Month-to-month — 45.96%
- **Highest tenure churn:** 0–12 months — 52.63%
- **Highest charge-group churn:** High — 49.58%
- **Highest support-ticket churn:** High — 46.99%
- **Highest internet-service churn:** No Internet Service — 45.45%
- **No Auto Pay:** 43.40% churn vs 30.19% with Auto Pay
- Higher satisfaction generally corresponded with lower churn.

### Statistical Finding

The Chi-Square test found strong evidence of an association between **Contract Type and Customer Churn**:

- **χ²:** 24.461
- **p-value:** 0.0000049
- **Degrees of freedom:** 2

> Contract type is statistically associated with customer churn, although this does not establish causation.

---

## 💡 Business Insights

The analysis suggests that customers who are:

- Newer
- On month-to-month contracts
- Paying higher monthly charges
- Less satisfied
- Generating more support tickets
- Not using Auto Pay

may represent higher-risk customer characteristics.

### Potential Actions

Management could investigate:

- Improving first-year customer onboarding
- Retention strategies for month-to-month customers
- Customer satisfaction issues
- Recurring support problems
- Pricing and perceived value
- Auto Pay adoption

---

## 🛠️ Tools & Skills

**Microsoft Excel 2025**

- Data Validation
- Excel Tables
- PivotTables
- Descriptive Analysis
- Customer Segmentation
- Churn Rate Analysis
- Statistical Testing
- Chi-Square Analysis
- Business Interpretation
- Data-Driven Recommendations

---

## 📁 Project Structure

```text
Churn Analysis/
├── Raw Data/
├── Analysed Data/
├── screenshots/
└── README.md

🔄 Analysis Workflow

Raw Data → Validation → Exploration → Statistical Testing → Business Insights → Recommendations

🚀 Future Development

Potential extensions include:

Churn prediction
Logistic regression
Customer risk scoring
AI-generated churn insights
Automated reporting with n8n