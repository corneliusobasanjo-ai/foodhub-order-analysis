# FoodHub Order Analysis: Exploratory Data Analysis for a Food-Delivery Platform

An exploratory data analysis (EDA) of 1,898 orders from **FoodHub**, a New York food-delivery app that connects customers with many restaurants. It covers demand, customer satisfaction, delivery performance and revenue, and ends with business recommendations to improve the customer experience.

> Foundations of Data Science project, **Applied AI and Data Science Program – MIT Professional Education**

---

## Key findings at a glance

| Metric | Result |
|---|:---:|
| Orders analysed | **1,898** (9 features, no missing values) |
| Orders with no customer rating | **736 (≈39%)** |
| Orders costing more than $20 | **29.24%** |
| Mean delivery time: weekdays vs weekends | **28.34 min vs 22.47 min** |
| Orders taking more than 60 min end-to-end (prep + delivery) | **200 (10.54%)** |
| Estimated platform revenue (tiered commission) | **$6,166.30** |
| Restaurants qualifying for promotion (>50 ratings, average >4) | **4** |

---

## Business problem

FoodHub earns a commission on each order from partner restaurants. The data science team asked:
- Which restaurants and cuisines drive demand, and when?
- How satisfied are customers, and how complete is the feedback?
- How fast are food preparation and delivery, and where are the bottlenecks?
- Which restaurants and customers should get promotions, and how much revenue does the platform earn?

## Data

Each row is one order. Fields: `order_id`, `customer_id`, `restaurant_name`, `cuisine_type`, `cost_of_the_order`, `day_of_the_week` (weekday or weekend), `rating` (1–5 or "Not given"), `food_preparation_time` and `delivery_time` in minutes. The dataset was provided through the program and is **not included** in this repository.

---

## Approach

1. **Data overview and quality checks:** shape, data types, missing values, summary statistics
2. **Univariate analysis:** distributions of every variable with count plots, histograms with KDE, and boxplots
3. **Multivariate analysis:** correlation heatmap; cost by cuisine; delivery time by day; preparation time by rating
4. **Business questions:** top restaurants and customers, promotion eligibility, a tiered-commission revenue model, and the share of orders over one hour end-to-end
5. **Recommendations** based on the findings

---

## Insights

### Demand is concentrated
The top 5 restaurants are Shake Shack (219 orders), The Meatball Shop (132), Blue Ribbon Sushi (119), Blue Ribbon Fried Chicken (96) and Parm (68). American cuisine leads overall and on weekends, followed by Japanese, Italian and Chinese.

<p align="center"><img src="images/top_restaurants.png" alt="Top 15 restaurants by number of orders" width="85%"></p>
<p align="center"><img src="images/cuisine_types.png" alt="Orders by cuisine type" width="80%"></p>

### Most demand comes on weekends, but weekday deliveries are slower
Weekends bring more than twice as many orders as weekdays. Even so, weekday deliveries take about **6 minutes longer** on average (28.34 vs 22.47 min). That points to weekday operations, such as traffic and courier availability, rather than demand.

<p align="center"><img src="images/delivery_time_by_day.png" alt="Delivery time by day of week" width="65%"></p>

### There's a large gap in customer feedback
736 orders (about 39%) have no rating. Among rated orders, 5 stars is the most common score, and ratings of 1 or 2 almost never appear.

<p align="center"><img src="images/ratings.png" alt="Distribution of ratings" width="60%"></p>

### Preparation time doesn't drive ratings
Preparation times are consistent (20–35 min, mean 27.4 min) and look similar across 3-, 4- and 5-star orders. Cost, preparation time and delivery time are almost uncorrelated with each other.

### Spending varies by cuisine
Median order cost differs by cuisine. That supports cuisine-specific pricing and promotions.

<p align="center"><img src="images/cost_by_cuisine.png" alt="Order cost by cuisine type" width="85%"></p>

### Revenue and promotions
- **Revenue model:** 25% commission on orders over $20 and 15% on orders over $5 up to $20 gives **$6,166.30** in total, with **$3,688.73** coming from orders over $20.
- **Promotion-eligible restaurants** (more than 50 ratings, average above 4): The Meatball Shop (4.51), Blue Ribbon Fried Chicken (4.33), Shake Shack (4.28) and Blue Ribbon Sushi (4.22).

---

## Recommendations

1. **Close the feedback gap:** prompt customers to rate in the app after delivery and offer small incentives. Better rating data supports quality control and restaurant evaluation.
2. **Fix weekday delivery speed:** add couriers at weekday peaks, improve routing, and look into the causes of slower weekday deliveries.
3. **Target the 10.5% of orders that take over an hour:** find out which restaurants, cuisines or zones cause them and work with those partners.
4. **Grow weekday demand:** run lunch-time and corporate promotions built around the most popular cuisines (American and Japanese).
5. **Use the top restaurants:** feature the four promotion-eligible restaurants in campaigns and co-marketing.
6. **Build a loyalty program:** extend the top-customer discount into a broader retention program for high-frequency customers.

---

## Tech stack

Python · pandas · NumPy · Matplotlib · Seaborn · Google Colab

## Repository structure

```
├── README.md
├── foodhub_order_analysis.ipynb   # data overview → univariate & multivariate EDA → business questions → recommendations
├── requirements.txt
└── images/                        # figures used in this README
```

## How to run

1. Open the notebook in Google Colab or Jupyter.
2. Place the dataset CSV in your Google Drive and update the file path in the loading cell.
3. Run all cells.

---

## Author

**Cornelius Obasanjo, PhD**. Postdoctoral Fellow, MIT · Chemical Engineer applying AI/ML to materials, energy and health
[LinkedIn](https://www.linkedin.com/in/cornelius-obasanjo) · [GitHub](https://github.com/corneliusobasanjo-ai)
