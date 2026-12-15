# Foodpanda Pakistan · Order and customer analysis

Follow the order records from the SQL script into the written report. Compare order volume with distinct customers to distinguish repeat activity from growth in the customer base.

[Portfolio](https://khurraminsights.github.io/Portfolio-/) · [Project index](https://github.com/khurraminsights/Portfolio-)

## Project files

- [Foodpanda_Pakistan.sql](./Foodpanda_Pakistan.sql)
- [Foodpanda Pakistan.pdf](./Foodpanda%20Pakistan.pdf)

<img width="2154" height="730" alt="Foodpanda Pakistan Analytics Banner" src="https://github.com/user-attachments/assets/aadeb6b6-fe51-4fb3-aebe-ddb78542888a" />

<div align="center">

![Foodpanda Pakistan SQL Analytics — portfolio cover](assets/foodpanda-sql-banner.png)


**Order performance · Restaurant insights · Delivery operations · Customer spending**

![SQL Server](https://img.shields.io/badge/Microsoft-SQL%20Server-CC2927?style=flat-square) ![T-SQL](https://img.shields.io/badge/Language-T--SQL-E50046?style=flat-square) ![Scope](https://img.shields.io/badge/Analysis-13%20business%20questions-18181B?style=flat-square) ![Type](https://img.shields.io/badge/Project-Independent%20case%20study-FD3A87?style=flat-square)

**A SQL Server portfolio project exploring how food-delivery orders, restaurant records, customers, and rider information can support operational decisions.**

[Overview](#executive-summary) · [Data model](#data-model) · [Business questions](#business-questions) · [SQL highlights](#sql-highlights) · [Quality review](#data-quality--limitations) · [Recommendations](#business-recommendations)

</div>

> **Independent portfolio project.** This SQL script contains a small, manually seeded demonstration dataset. It is not Foodpanda's proprietary data and does not establish the company's real revenue, delivery performance, customer behavior, or operational results. Foodpanda is referenced solely as the theme of the case study.

## Executive summary

This project examines common decisions in a food-delivery business: which products contribute order value, how customers and restaurants compare, which delivery methods take longer, and where cancellations occur. I designed a SQL Server schema containing an order fact table and five supporting dimension tables, seeded demonstration records, and wrote **13 analytical queries** spanning commercial and operational questions.

The work demonstrates **relational modeling, multi-table JOINs, aggregation, ranking, filtering, date grouping, and conditional counting**. A technical audit also identified opportunities to improve query correctness and measurement definitions; these are documented below rather than hidden behind polished visuals.

## Project snapshot

| Dimension | Evidence from uploaded SQL script |
|---|---|
| Technology | Microsoft SQL Server / T-SQL |
| Tables | 1 fact table + 5 dimensions |
| Seeded records | 10 orders, 10 customers, 10 restaurants, 10 products, 10 delivery records, 10 dates |
| Questions | 13 numbered business questions (Q1–Q13) |
| Order statuses | 6 delivered, 2 cancelled, 2 pending |
| Total recorded order value | **PKR 7,950** across all 10 seeded orders; **not** realized sales or actual Foodpanda revenue |
| Delivered-order value | **PKR 4,500**, based only on rows with `OrderStatus = 'Delivered'` |

*Amounts are computed from the supplied sample `Quantity × UnitPrice`; they are illustrative, not business-wide KPIs.*

## Business objectives

- Examine **product and category performance** using order-level amounts.
- Compare **restaurants and customer spending**.
- Study **delivery duration, vehicle type, and on-time flags**.
- Review **cancellations, payment preferences, monthly patterns, and repeat orders**.
- Translate query outputs into **cautious, measurable operational recommendations**.

## Data model

The SQL script creates the following tables:

| Table | Grain and role | Key fields |
|---|---|---|
| `FactOrders` | One row per seeded order | `OrderID`, dimension IDs, `Quantity`, `UnitPrice`, `PaymentMethod`, `OrderStatus` |
| `DimCustomers` | One row per customer | `CustomerID`, `City`, `SignupDate` |
| `DimRestaurants` | One row per restaurant | `RestaurantID`, `City`, `CuisineType`, `Rating` |
| `DimProducts` | One row per product | `ProductID`, `Category`, `Price`, `RestaurantID` |
| `DimDelivery` | One row per delivery record | `DeliveryID`, `VehicleType`, `DeliveryDurationMins`, `OnTimeDelivery` |
| `DimTime` | One row per included date key | `TimeID`, `OrderDate`, `OrderMonth`, `OrderYear`, `IsWeekend` |

```text
DimCustomers ────┐
DimRestaurants ──┤
DimProducts ─────┤
DimDelivery ─────┼── FactOrders
DimTime ────────┘
```

`FactOrders.TotalAmount` is a **persisted computed column** defined as `Quantity * UnitPrice`. The original script explicitly defines a foreign key from `DimProducts.RestaurantID` to `DimRestaurants.RestaurantID`; its other order dimension IDs are not declared with foreign-key constraints. Those constraints are a recommended improvement.

## Business questions

| # | Analytical question | SQL technique |
|---:|---|---|
| 1 | Top five products by order value | `TOP`, `SUM`, `JOIN`, `GROUP BY` |
| 2 | Restaurants by average order value | `AVG`, `JOIN` |
| 3 | City with the most customers | `COUNT`, `GROUP BY` |
| 4 | Average delivery duration by vehicle | `AVG`, `GROUP BY` |
| 5 | Share of delivery records marked on time | Conditional aggregation over `DimDelivery` |
| 6 | Monthly recorded order value | Date-dimension JOIN and aggregation |
| 7 | Top five customers by order value | `TOP`, `SUM`, `JOIN` |
| 8 | Category with highest order value | Grouped revenue ranking — **query correction needed** |
| 9 | Restaurant cancellation percentages | Conditional `COUNT` and grouping |
| 10 | Delivery records above average duration | Scalar subquery and comparison |
| 11 | Peak ordering hours by city | **Not measurable**: order timestamps are absent |
| 12 | Payment method distribution | `COUNT`, percentage calculation |
| 13 | Customers making repeat orders in a month | Grouping and `HAVING` — **JOIN correction needed** |

**Interpretation note:** Unless explicitly filtered, the original order-value queries include `Delivered`, `Pending`, and `Cancelled` orders. They measure **recorded order value**, not completed revenue.

## SQL highlights

### 01. Product performance — top five by recorded order value

```sql
SELECT TOP (5)
    p.ProductName,
    SUM(f.TotalAmount) AS RecordedOrderValuePKR
FROM FactOrders AS f
JOIN DimProducts AS p
    ON f.ProductID = p.ProductID
GROUP BY p.ProductID, p.ProductName
ORDER BY RecordedOrderValuePKR DESC;
```

**Business use:** Identify products contributing the highest amount across the sample order records. For actual completed revenue, filter to delivered orders and clarify refund rules.

### 02. Restaurant cancellation rate — numeric, sortable result

```sql
SELECT
    r.RestaurantName,
    COUNT(*) AS TotalOrders,
    SUM(CASE WHEN f.OrderStatus = 'Cancelled' THEN 1 ELSE 0 END)
        AS CancelledOrders,
    CAST(100.0 * SUM(CASE WHEN f.OrderStatus = 'Cancelled' THEN 1 ELSE 0 END)
         / NULLIF(COUNT(*), 0) AS decimal(6,2)) AS CancellationRatePct
FROM FactOrders AS f
JOIN DimRestaurants AS r
    ON f.RestaurantID = r.RestaurantID
GROUP BY r.RestaurantID, r.RestaurantName
ORDER BY CancellationRatePct DESC, TotalOrders DESC;
```

**Business use:** Prioritize restaurant-level follow-up. A single cancelled order in a very small sample is not evidence of persistent operational underperformance.

### 03. Corrected category ranking

The original Q8 ends with `ORDER BY Category DESC`, which sorts category names rather than order value. A correct ranking is:

```sql
SELECT TOP (1) WITH TIES
    p.Category,
    SUM(f.TotalAmount) AS RecordedOrderValuePKR
FROM FactOrders AS f
JOIN DimProducts AS p
    ON f.ProductID = p.ProductID
GROUP BY p.Category
ORDER BY SUM(f.TotalAmount) DESC;
```

### 04. Corrected repeat-order logic

The original Q13 joins customers using `c.CustomerID = c.CustomerID`, a self-comparison that creates incorrect matches. Use the order's customer key instead:

```sql
SELECT
    c.CustomerID,
    c.CustomerName,
    YEAR(t.OrderDate) AS OrderYear,
    MONTH(t.OrderDate) AS OrderMonth,
    COUNT(DISTINCT f.OrderID) AS OrderCount
FROM FactOrders AS f
JOIN DimCustomers AS c
    ON c.CustomerID = f.CustomerID
JOIN DimTime AS t
    ON t.TimeID = f.TimeID
GROUP BY c.CustomerID, c.CustomerName,
         YEAR(t.OrderDate), MONTH(t.OrderDate)
HAVING COUNT(DISTINCT f.OrderID) > 1
ORDER BY OrderCount DESC;
```

### 05. Payment preferences

```sql
SELECT
    PaymentMethod,
    COUNT(*) AS OrderCount,
    CAST(100.0 * COUNT(*) /
         NULLIF((SELECT COUNT(*) FROM FactOrders), 0)
         AS decimal(6,2)) AS ShareOfOrdersPct
FROM FactOrders
GROUP BY PaymentMethod
ORDER BY OrderCount DESC;
```

**Business use:** Describe how payment methods are distributed within this sample; don't generalize the result to all Pakistani delivery customers.

## Data quality & limitations

An effective analyst documents what a dataset **cannot** establish.

| Finding in supplied script | Why it matters | Recommended improvement |
|---|---|---|
| Only **10 seeded orders** | Percentages and rankings are unstable | Add a larger, time-spanning dataset before interpreting trends |
| `DimTime` has dates but no order timestamps | Q11 cannot measure ordering hour | Add `OrderDateTime` (or order time) to the fact table |
| Q3 counts customer rows as “active” | Registration does not prove activity | Count customers with qualifying completed orders in a defined period |
| Q5 measures flags in `DimDelivery` | Includes delivery records not necessarily tied to completed orders | Join delivered orders to their delivery records and define the denominator |
| Q8 sorts by category instead of summed value | Returns a potentially wrong top category | Sort by the calculated metric |
| Q13 has an incorrect JOIN condition | Causes spurious repeat-order counts | Join on `c.CustomerID = f.CustomerID` |
| Some order/product/restaurant IDs are not aligned to the product's parent restaurant | Product-based and restaurant-based comparisons may be inconsistent | Add validation checks and appropriate integrity rules |
| Fact table lacks explicit dimension foreign keys | Orphaned IDs may go undetected | Add foreign-key constraints after validating records |
| Aggregations include all order statuses by default | Cancelled/pending orders inflate “sales” if treated as revenue | Separate recorded order value from completed sales |
| Brand-related claims aren't sourced from company data | Portfolio scenarios can be mistaken for real company results | Preserve the independent-case-study disclaimer |

## Business recommendations

These are **testable next steps**, not proven financial outcomes:

1. **Revenue reporting:** Separate delivered-order value from cancelled and pending value; track them consistently each month.
2. **Restaurant monitoring:** Review cancellation rate together with order volume and cancellation reason, not percentages alone.
3. **Delivery operations:** Compare duration and on-time performance across vehicle types **after** linking eligible delivered orders.
4. **Customer behavior:** Define an active customer using actual order activity and expand the sample before segmenting cities.
5. **Data integrity:** Enforce valid dimension relationships, aligned product-to-restaurant assignments, and correct date fields.

## Skills demonstrated

**T-SQL:** `CREATE TABLE`, `INSERT`, computed columns, `JOIN`, `TOP`, `SUM`, `AVG`, `COUNT`, `GROUP BY`, `HAVING`, conditional aggregates, scalar subqueries, and date functions.

**Analytics:** KPI definition, dimensional thinking, customer/restaurant segmentation, operational exception analysis, query debugging, and critical interpretation of small datasets.

## Run the project

1. Open SQL Server Management Studio (SSMS).
2. Open [`Foodpanda_Pakistan.sql`](Foodpanda_Pakistan.sql).
3. Review database creation and inserts, then execute the script in an appropriate development SQL Server instance.
4. Run the analytical queries and compare outputs with the business questions.
5. Review the corrections and limitations above before using outputs in a portfolio presentation.

> **Execution note:** The uploaded script has been inspected as text. Its execution against SQL Server has not been independently tested here. The examples above are proposed query corrections.

## Future enhancements

- Add realistic, time-stamped, multi-month order transactions.
- Introduce data-quality tests and complete foreign-key relationships.
- Improve delivery event and cancellation-reason tracking.
- Build verified SQL views for consistent operational reporting.
- Optionally create a Power BI dashboard **after** measures and query outputs are validated.

---

<div align="center">

**Khurram Naveed** · Data Analyst | SQL Server | Business Intelligence

[GitHub](https://github.com/khurraminsights) · [Portfolio repositories](https://github.com/khurraminsights?tab=repositories) · [LinkedIn](https://www.linkedin.com/in/khurram-naveed-0083851aa/)

*Independent educational analysis — no endorsement or access to Foodpanda internal data implied.*

</div>
