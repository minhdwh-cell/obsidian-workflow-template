TABLE customer, sum(total) AS "Total Sales"
FROM "04_Invoices"
WHERE payment_status = "paid" AND created >= date(2026-01-01)
GROUP BY customer
SORT sum(total) DESC
