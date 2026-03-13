# E-Commerce Conversion Funnel & Customer Behaviour Analysis

## Project Overview

Online marketplaces often experience **high browsing traffic but relatively low purchase conversion**. Understanding where customers drop off in the purchasing journey is critical for improving revenue without increasing marketing spend.

This project analyses user interaction data from an e-commerce platform to understand customer behaviour across the shopping funnel, identify conversion drivers, and uncover product-level opportunities to improve purchase rates.

---

# Business Problem

The marketplace experiences substantial customer activity, but a relatively small percentage of browsing sessions lead to completed purchases.

The business wants to understand:

* Where users drop off in the **shopping funnel**
* Whether **product pricing influences conversion**
* Which **categories perform better or worse**
* Which **products attract attention but fail to convert**

The goal is to identify **conversion bottlenecks and missed revenue opportunities**.

---

# Dataset

The dataset contains user interaction events across an e-commerce platform, including:

| Field         | Description                        |
| ------------- | ---------------------------------- |
| event_time    | Timestamp of user action           |
| event_type    | User action (view, cart, purchase) |
| product_id    | Product identifier                 |
| category_code | Product category                   |
| brand         | Product brand                      |
| price         | Product price                      |
| user_id       | Customer identifier                |
| user_session  | Session identifier                 |

The dataset allows reconstruction of the full customer journey:

```text
View → Cart → Purchase
```

---

# Analytical Approach

The analysis was conducted in three stages:

## 1. Funnel Analysis

To understand user behaviour across the shopping journey.

Metrics analysed:

* Total product views
* Cart additions
* Completed purchases
* Conversion rates between each stage

---

## 2. Conversion Drivers

To identify factors influencing purchase behaviour.

Analysis included:

* Conversion by price band
* Category-level conversion performance
* Price sensitivity across categories
* Relationship between product price and conversion

---

## 3. Product-Level Insights

To identify individual products attracting attention but failing to convert.

This highlights **missed revenue opportunities**.

---

# Key Findings

## Funnel Performance

| Metric              | Result |
| ------------------- | ------ |
| Total View Sessions | ~793K  |
| Cart Sessions       | ~54K   |
| Purchase Sessions   | ~37K   |

Conversion rates:

| Funnel Stage     | Conversion |
| ---------------- | ---------- |
| View → Cart      | **8.45%**  |
| Cart → Purchase  | **58.99%** |
| Cart Abandonment | **49.69%** |

### Insight

The largest drop-off occurs between:

```text
Product View → Add to Cart
```

This suggests that many users browse products but **do not proceed to cart**, indicating potential issues with product appeal or perceived value.

---

# Price and Conversion

Conversion performance across price bands:

| Price Band | Conversion Rate |
| ---------- | --------------- |
| 0–50       | ~4.6%           |
| 50–200     | ~4.4%           |
| 200–500    | **~6.5%**       |
| 500+       | ~4.6%           |

### Insight

Higher prices **do not consistently reduce conversion**. In fact, mid-range products (200–500) show the strongest conversion performance.

This suggests that **price alone is not the primary driver of low purchase rates**.

---

# Category-Level Behaviour

Further analysis revealed that **price sensitivity varies by category**.

Examples:

* **Computers** show strong conversion even at higher price levels.
* **Electronics** receive high browsing traffic but lower conversion.
* **Appliances** show stronger price sensitivity at higher price ranges.

This suggests the need for **category-specific pricing and merchandising strategies**.

---

# Product-Level Opportunities

The analysis identified products with:

```text
High views but low purchases
```

These products represent potential optimisation opportunities.

Possible causes include:

* non-competitive pricing
* weak product descriptions
* limited product reviews
* lack of buyer confidence

Optimising these products could significantly improve overall marketplace conversion.

---

# Business Recommendations

Based on the findings, the following actions are recommended:

### Improve Product Page Performance

Enhance product descriptions, images, and trust signals (reviews, ratings) to encourage cart additions.

### Investigate Low-Conversion Products

Products with high views but low purchases should be reviewed for pricing competitiveness and product positioning.

### Implement Category-Specific Pricing Strategies

Because price sensitivity varies by category, pricing strategies should be tailored accordingly.

---

# Next Step: Customer Cohort Analysis

To complement the funnel analysis, cohort analysis will be conducted to understand:

* customer retention behaviour
* repeat purchase patterns
* long-term customer value

This will help determine whether the marketplace struggles primarily with **conversion or customer retention**.

---

# Tools & Technologies

* **SQL (Databricks / Spark SQL)** for data transformation and analysis
* **Databricks Dashboards** for visualisation
* Event-level behavioural dataset for funnel reconstruction

---

# Skills Demonstrated

* Funnel analysis
* Conversion optimisation analysis
* Behavioural analytics
* SQL analytics using CTEs
* Data visualisation and dashboard design
* Product analytics and business insight generation


