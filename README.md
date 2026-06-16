# **Customer Segmentation & Retention Strategy using RFM Analysis**

## **Project Overview**

This project focuses on identifying customer segments that require proactive retention attention before deploying machine-learning churn prediction models.

The analysis combines:

* RFM (Recency, Frequency, Monetary) analysis,  
* behavioural signals,  
* customer engagement activity,  
* support interactions,  
* return/refund behaviour,  
* discount sensitivity,

to create actionable customer segments and business-focused retention strategies.

---

# **Objective**

The primary objective of this project is to:

* identify valuable and high-risk customer groups,  
* understand customer behavioural patterns,  
* recommend targeted retention actions,  
* optimize retention campaign spending,  
* support business decision-making before ML deployment.

---

# **Datasets Used**

| Dataset | Description |
| ----- | ----- |
| customers.csv | Customer demographic and profile information |
| orders.csv | Transaction and order history |
| support\_tickets.csv | Customer support interactions |
| web\_events\_snapshot.csv | Web and app engagement metrics |
| churn\_labels.csv | Customer churn labels |
| rfm\_modeling\_snapshot.csv | Aggregated customer-level behavioural dataset |

---

# **Features Used for Segmentation**

## **RFM Features**

The following RFM variables were used:

* `recency_days`  
* `frequency_180d`  
* `monetary_180d`

---

## **Additional Behavioural Signals**

To improve segmentation quality, the following non-RFM signals were included:

* support-ticket count,  
* return/refund rate,  
* sessions and app activity,  
* campaign engagement,  
* discount usage.

These signals help identify:

* dissatisfied customers,  
* disengaged customers,  
* discount-dependent customers,  
* operational-risk customers.

---

# **Customer Segments Created**

The project includes the following customer segments:

| Segment | Description |
| ----- | ----- |
| Champions | Highly active and high-value loyal customers |
| Loyal Customers | Frequent repeat purchasers |
| At-Risk Customers | Customers showing declining engagement |
| Dormant Customers | Inactive or disengaged customers |
| Discount Sensitive Customers | Customers dependent on promotional discounts |
| High-Value but Unhappy Customers | Valuable customers showing dissatisfaction signals |

---

# **Key Business Insights**

* Low engagement activity strongly correlates with churn behaviour.  
* High return rates and support complaints increase churn risk.  
* Certain customers remain financially valuable despite dissatisfaction signals.  
* Discount-sensitive customers may reduce long-term profitability.  
* Early intervention is more cost-effective than customer reacquisition.

---

# **Retention Strategy Highlights**

## **High-Value but Unhappy Customers**

* Priority customer support  
* Faster issue resolution  
* Personalized recovery outreach

## **At-Risk Customers**

* Re-engagement campaigns  
* Product recommendations  
* Reminder notifications

## **Dormant Customers**

* Automated win-back campaigns  
* Limited-time offers

## **Champions & Loyal Customers**

* VIP rewards  
* Loyalty benefits  
* Exclusive launches

---

# **Campaign Budget Prioritization**

Given a limited retention budget, recommended prioritization is:

1. High-Value but Unhappy Customers  
2. At-Risk Customers  
3. Loyal Customers  
4. Dormant Customers

This prioritization balances:

* churn probability,  
* customer lifetime value,  
* expected retention ROI.

---

# **Files Included**

| File | Purpose |
| ----- | ----- |
| 01\_rfm\_segmentation.ipynb | Main segmentation notebook |
| segments.csv | Final customer segmentation output |
| retention\_strategy.md | Segment explanations and retention recommendations |
| requirements.txt | Project dependencies |
| README.md | Project documentation |

---

# **Technologies Used**

* Python  
* Pandas  
* NumPy  
* Matplotlib  
* Seaborn  
* Jupyter Notebook

---

# **Project Structure**

part\_2\_rfm\_segmentation/  
│  
├── data/  
├── notebooks/  
│   └── 01\_rfm\_segmentation.ipynb  
│  
├── reports/  
│   └── retention\_strategy.md  
│  
├── outputs/  
│   └── segments.csv  
│  
├── requirements.txt  
└── README.md

---

# **How to Run**

## **Install Dependencies**

pip install \-r requirements.txt

## **Launch Notebook**

jupyter notebook

Open:

01\_rfm\_segmentation.ipynb

---

# **Business Goal**

The ultimate goal of this project is to help the company:

* reduce customer churn,  
* improve retention efficiency,  
* personalize retention strategies,  
* optimize campaign spending,  
* improve customer lifetime value through data-driven segmentation.
