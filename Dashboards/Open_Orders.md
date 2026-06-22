TABLE id AS "SO", customer, created, due_date, total, status
FROM "03_Orders"
WHERE type = "sales_order" AND status != "closed" AND status != "fulfilled"
SORT due_date ASC
