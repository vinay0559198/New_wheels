# New Wheels sales and shipping analysis

**Why are fewer customers ordering pre-owned vehicles from New Wheels?** This MySQL project examines four quarters of orders, shipping times, and after-sales feedback. It gives the resale company’s leadership a way to track the decline and decide where to investigate first.

Start with the [business report](New%20Wheels_vinay.pdf) for the case and analysis. The [MySQL dump](new_wheels_project_dumpfile.sql) contains the table definitions and records.

## Quarterly trends

The 1,000 orders in `order_t` show three trends moving together.

| Quarter | Orders | Average days to shipment | Good or very good feedback |
| --- | ---: | ---: | ---: |
| Q1 | 310 | 57.2 | 58.7% |
| Q2 | 262 | 71.1 | 50.8% |
| Q3 | 229 | 117.8 | 37.6% |
| Q4 | 199 | 174.1 | 20.1% |

Order volume fell **35.8%** from Q1 to Q4. Average time from order to shipment roughly tripled. The dates measure time to dispatch, so they cannot tell us when the vehicle arrived. Comparing shipping modes and customer feedback within each quarter would help investigate the relationship.

## Reproduce the table

Use a separate MySQL schema for the dump. It drops and recreates tables with matching names. After importing the file, run this query to calculate the figures above.

```sql
SELECT
    quarter_number,
    COUNT(*) AS orders,
    ROUND(AVG(DATEDIFF(ship_date, order_date)), 1) AS days_to_ship,
    ROUND(100 * AVG(CASE WHEN customer_feedback IN ('Good', 'Very Good')
                         THEN 1 ELSE 0 END), 1) AS positive_pct
FROM order_t
GROUP BY quarter_number
ORDER BY quarter_number;
```

## Explore the other tables

Join `order_t` to `customer_t` on `customer_id` to compare orders by state, to `product_t` on `product_id` to rank vehicle makers, or to `shipper_t` on `shipper_id` to examine dispatch times by carrier. Use `COUNT(DISTINCT o.customer_id)` to count unique buyers when `order_t` has the alias `o`.
