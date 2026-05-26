# 🍕 Food Delivery Analytics Dashboard — Power BI

A complete **5-page interactive Power BI dashboard** built on a food delivery dataset covering sales performance, customer behaviour, restaurant insights, delivery agent performance, and an operational overview.

---

## 📊 Dashboard Pages

### 1. Sales Performance
Tracks overall revenue and order trends over time.

**KPIs:**
- Total Revenue
- Total Orders
- Total Customers
- Average Delivery time
- Total Discount Given

**Charts:**
- Monthly revenue trend (Line chart)
- Revenue by city (Bar chart)
- Payment method split (Pie chart)
- Orders by day of week (Clustered bar)
- Slicers (Month Name, City, Payment method)
---

### 2. Customer Analysis
Understands customer behaviour, demographics, and loyalty.

**KPIs:**
- Total Customers
- New vs Returning Customers
- Average Orders per Customer
- Total orders

**Charts:**
- New Customers per Month (Line chart)
- Orders by gender (Donut chart)
- Top 10 customers by order value (Bar chart)
- Customer distribution by city (Map or Bar chart)

---

### 3. Restaurant & Menu Analysis
Evaluates restaurant performance and popular menu items.

**KPIs:**
- Total Restaurants
- Average Restaurant Rating
- Top Cuisine Type
- Most order Items

**Charts:**
- Top 5 Most order Items (Bar chart)
- Top 10 Restaurant by revenue (Bar chart)
- order by cuisine type (Donut Charts)
- Restaurant by city (Map)

---

### 4. Delivery Agent Performance
Measures how efficiently delivery agents are performing.

**KPIs:**
- Average Delivery Time
- Average Agent Rating
- Fastest Deliveries time
- Active Agents

**Charts:**
- Top agents by deliveries (Bar chart)
- Avg delivery time by agent (Horizontal bar)
- Agent rating distribution (Clustered bar)
- Total Deliveries by month and Agent Name(Line chart)
- Agent performance by city (Matrix table)


---

### 5. Operational Overview
A summary dashboard combining highlights from all 4 pages — the CEO view.

**KPIs:**
- Total Revenue
- Total Orders
- Average Order Value
- Average Delivery Time
- Customer Satisfaction (Avg Rating)

**Charts:**
- Monthly revenue trend (Line chart)
- Top 5 restaurants by orders (Bar chart)
- Orders by city (Donut chart)
- Payment method split (Pie chart)
- Average Delivery Time by City (Clustered Column Chart)

---

## 🗄️ Dataset Tables

| Table | Columns |
|---|---|
| `customers` | customer_id, name, city, signup_date, gender |
| `orders` | order_id, customer_id, restaurant_id, agent_id, order_date, order_amount, discount, payment_method, delivery_time |
| `order_items` | order_item_id, order_id, item_name, quantity, price |
| `restaurants` | restaurant_id, restaurant_name, city, cuisine, rating |
| `delivery_agent` | agent_id, agent_name, city, joining_date, rating |

---

## 🔗 Data Model Relationships

```
customers       →  orders          (customer_id)
restaurants     →  orders          (restaurant_id)
delivery_agent  →  orders          (agent_id)
orders          →  order_items     (order_id)
```

All relationships are **One-to-Many** with single cross-filter direction.

---

## 📐 DAX Measures Used

```dax
Total Revenue = SUM(orders[order_amount])

Total Orders = COUNT(orders[order_id])

Avg Order Value = AVERAGE(orders[order_amount])

Net revenue = [Total Revenue]-[Total discount Given]

New customers = DISTINCTCOUNT(Customers[customer_id])

Total Deliveries = COUNT(orders[order_id])

Avg Delivery Time = AVERAGE(orders[delivery_time])

Avg Agent Rating = AVERAGE(delivery_agent[rating])

Total Customers = DISTINCTCOUNT(orders[customer_id])

Total Discount = SUM(orders[discount])

Restaurant Net Revenue = SUM(orders[order_amount])- SUM(orders[discount])

Restaurant Revenue = SUM(orders[order_amount])

Top 10 Restaurant Revenue = if(
    RANKX(
        ALL(restaurants[restaurant_name]),
        CALCULATE(SUM(orders[order_amount])),
        ,DESC,
        Dense
    ) <=10,
    SUM(orders[order_amount]))

Returning Customers = 
    COUNTROWS(
        FILTER(
            VALUES(orders[customer_id]),
            CALCULATE(COUNTROWS(orders)) > 1
        )
    )

    Top 5 Items by Quantity = if(
    RANKX(
        ALL(order_items[item_name]),CALCULATE(SUM(order_items[quantity])),
        ,DESC,
        Dense
    ) <=5,
    SUM(order_items[quantity])
)

Deliveries per Agent = 
DIVIDE([Total Orders], DISTINCTCOUNT(orders[agent_id]))

High Rated Agents = 
CALCULATE(
    DISTINCTCOUNT(delivery_agent[agent_id]),
    delivery_agent[rating] >= 4
)

```

---

## 🧮 Calculated Columns Used

```dax
-- Rating group for agents
Rating Group = 
SWITCH(TRUE(),
    delivery_agent[rating] >= 4.5, "Excellent (4.5+)",
    delivery_agent[rating] >= 4.0, "Good (4.0-4.4)",
    delivery_agent[rating] >= 3.5, "Average (3.5-3.9)",
    delivery_agent[rating] < 3.5,  "Poor (Below 3.5)",
    "Unknown"
)
```

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard development |
| Power Query | Data transformation and cleaning |
| DAX | Measures and calculated columns |
| Excel / CSV | Data source files |
| GitHub | Version control and sharing |

---

## 📁 Project Structure

```
food-delivery-dashboard/
│
├── dashboard1.pbix          # Main Power BI report file
├── data/
│   ├── customers.csv
│   ├── orders.csv
│   ├── order_items.csv
│   ├── restaurants.csv
│   └── delivery_agent.csv
│
├── screenshots/
│   ├── sales_performance.png
│   ├── customer_analysis.png
│   ├── restaurant_menu.png
│   ├── delivery_agent.png
│   └── operational_overview.png
│
└── README.md
```

---

## 🚀 How to Run

1. Clone this repository:
```bash
https://github.com/Agnihotri-26/Food-Delivery-Dashboard-Power-bi.git
```

2. Open `dashboard1.pbix` in **Power BI Desktop**

3. Go to **Home → Transform Data** and update the file paths for each CSV under **Source** in Applied Steps to match your local folder path

4. Click **Close & Apply**

5. The dashboard will load with all 5 pages ready to explore

---

## 📸 Screenshots

> Add screenshots of each dashboard page here after taking them in Power BI
> File → Export → Export to PDF or use Snipping Tool

| Page | Preview |
|---|---|
| Sales Performance | 
| Customer Analysis | 
| Restaurant & Menu | 
| Delivery Agent | 
| Operational Overview | 

---

## 💡 Key Insights This Dashboard Answers

- Which city generates the most revenue?
ANS:  "Mumbai generates the highest revenue at ₹306.33K, contributing % of total revenue, as shown in the city-level bar chart on the Restaurant & Menu Analysis page."

- Which restaurant has the highest orders and best rating?
ANS:  "Restaurant Dehli Darbar leads with 9  orders per restaurant and an average rating of 3.5/5, as shown in the restaurant performance bar chart."

- Who are the top performing delivery agents?
ANS: "Agent Rahul leads with X deliveries at an average time of X mins. The pivot table on the Delivery Agent page provides a full breakdown by agent and city."

- What is the average delivery time and how does it vary by agent?
ANS:  "The overall average delivery time is X minutes. Agent X is the fastest at X mins, while the slowest takes X mins, as shown in the agent performance column chart."

- Which payment method is most popular?
 ANS: "Cash on Delivery / UPI / Card (whichever applies) is the most used payment method, accounting for X% of all orders."

- How has revenue trended month over month?
ANS:  "Revenue shows an upward trend from January to March, with a peak in X month at ₹X, followed by a slight dip in X. Overall MoM growth is X%."

- Which cuisine type is most ordered?
ANS:  "Indian/Chinese/Pizza (check your Top Cuisine Type card) is the most ordered cuisine, making up X% of total orders and ₹X in revenue."

- What is the gender split of customers?
"Male customers account for X% and female customers X% of total orders. The trend line shows female customer acquisition growing faster in recent months."

---

## 🙋 Author

**Your Name**
- GitHub: [Agnihotri-26](https://github.com/Agnihotri-26/Food-Delivery-Dashboard-Power-bi.git)
- LinkedIn: [sonaliagnihotri23](https://www.linkedin.com/in/sonali-agnihotri-a33a4320a/?skipRedirect=true)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
