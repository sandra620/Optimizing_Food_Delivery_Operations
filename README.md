# Optimizing Food Delivery Operations

An exploratory data analysis (EDA) project examining order data from **FoodHub**, a food delivery aggregator, to uncover operational inefficiencies and identify opportunities to improve customer experience.


## Problem Statement

FoodHub connects customers to multiple restaurants through a single smartphone app, earning revenue via fixed margins on each order. As the number of restaurants and orders grows, maintaining fast delivery times and high customer satisfaction becomes increasingly complex.

This project analyzes FoodHub's order data to answer key business questions:

- Which restaurants and cuisines are most popular?
- What does the distribution of order costs and delivery times look like?
- Are there patterns in demand across weekdays vs. weekends?
- What factors are associated with longer delivery or preparation times?
- What proportion of customers leave ratings, and what do those ratings reveal?

The goal is to transform raw operational data into actionable insights that help FoodHub reduce delivery times, improve customer ratings, and allocate resources more effectively.


##  Dataset

**File:** `foodhub_order.csv`

**Key columns include:**
| Column | Description |
|---|---|
| `order_id` | Unique identifier for each order |
| `customer_id` | Unique identifier for each customer |
| `restaurant_name` | Name of the restaurant |
| `cuisine_type` | Type of cuisine ordered |
| `cost_of_the_order` | Cost of the order in USD |
| `day_of_the_week` | Whether the order was placed on a weekday or weekend |
| `rating` | Customer rating (or "Not given") |
| `food_preparation_time` | Time taken by the restaurant to prepare the food (minutes) |
| `delivery_time` | Time taken to deliver the order (minutes) |


## Analysis Overview

The notebook covers:

1. **Data Sanity Checks** — shape, data types, duplicates, and missing values
2. **Univariate Analysis** — distributions of cost, delivery time, food preparation time, ratings, and cuisine types
3. **Bivariate Analysis** — relationships between day of the week, delivery time, cuisine type, and cost
4. **Key Metrics** — mean delivery time, percentage of high-value orders, top customers, most popular restaurants


## Conclusions

- **No data quality issues** were found — the dataset contained no duplicates or missing values, making it reliable for analysis.
- **A large portion of orders go unrated**, with "Not given" being the most frequent rating value. This limits the platform's ability to use ratings as a quality signal.
- **The top 10 restaurants** account for a disproportionately high share of orders, indicating strong concentration in demand.
- **Weekend orders** show a different pattern in delivery and preparation times compared to weekdays, suggesting demand surges affect operational efficiency.
- **Order costs are right-skewed**, with a notable share of orders exceeding $20 — indicating a segment of high-value customers worth retaining.
- **Cuisine type influences order cost**, with some cuisines consistently attracting higher-value orders.
- **Food preparation time and delivery time** show weak correlation with each other, suggesting they are independent bottlenecks that need to be addressed separately.
- **Mean delivery time** is relatively high, pointing to room for improvement in last-mile logistics.


##  Recommendations

1. **Incentivize customers to leave ratings.** Since most orders go unrated, FoodHub should introduce post-delivery prompts or small loyalty rewards to increase rating participation. Ratings are essential for quality control and restaurant accountability.

2. **Partner more strategically with top restaurants.** The high order concentration among a few restaurants suggests FoodHub should negotiate priority service agreements or dedicated delivery slots with these partners to protect reliability at scale.

3. **Optimize delivery staffing for weekends.** Weekend order patterns suggest demand spikes that strain delivery capacity. Proactive scheduling and surge-based driver incentives can reduce weekend delivery times.

4. **Address food preparation time as a separate bottleneck.** Since preparation time is not strongly correlated with delivery time, reducing total wait time requires tackling restaurant-side delays independently — for example, by flagging restaurants with consistently high prep times and working with them on kitchen workflow improvements.

5. **Target high-value customers with retention strategies.** The segment placing orders above $20 and repeat customers (top customer IDs) represent significant revenue. Personalized offers, priority delivery, or a premium membership tier could improve their loyalty.

6. **Diversify cuisine options strategically.** Some cuisine types attract higher-cost orders. Expanding restaurant partnerships in those categories could increase average order value across the platform.


##  Tech Stack

- **Python** — pandas, NumPy
- **Visualization** — Matplotlib, Seaborn
- **Environment** — Jupyter Notebook
