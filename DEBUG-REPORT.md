# DEBUG-REPORT.md

# Bug 1: Orders With Missing Customer Records

## Symptom

Some orders appear with a customer_id but have no matching customer record.

## Reproduction Query

```sql
SELECT
    o.id AS order_id,
    o.customer_id,
    c.name AS customer_name
FROM orders o
LEFT JOIN customers c
    ON o.customer_id = c.id
WHERE c.id IS NULL;
```

## Result

The query returns:

| order_id | customer_id |
| -------- | ----------- |
| 3        | 9999        |
| 4        | 9999        |

Orders 3 and 4 reference a customer that does not exist.

---

# Bug 2: Negative Product Inventory

## Symptom

Some products have inventory counts below zero.

## Reproduction Query

```sql
SELECT
    id,
    name,
    sku,
    inventory_count
FROM products
WHERE inventory_count < 0;
```

## Result

The query returns:

| id | name             | inventory_count |
| -- | ---------------- | --------------- |
| 2  | Wireless Mouse   | -3              |
| 3  | USB-C Cable (1m) | -5              |

Negative inventory exists in the database.

---

# Bug 3: Duplicate Payments For A Single Order

## Symptom

Some orders have multiple payment records, creating ambiguous payment status.

## Reproduction Query

```sql
SELECT
    order_id,
    COUNT(*) AS payment_count
FROM payments
GROUP BY order_id
HAVING COUNT(*) > 1;
```

## Result

The query returns:

| order_id | payment_count |
| -------- | ------------- |
| 1        | 2             |

Order 1 has multiple payment records even though only one payment record should exist per order.

---

# Investigation Status

Reproduction complete.

Root cause analysis and schema fixes have not yet been applied.

```
```
