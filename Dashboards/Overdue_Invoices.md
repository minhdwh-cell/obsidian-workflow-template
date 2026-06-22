TABLE id AS "Invoice", customer, due_date, total, payment_status
FROM "04_Invoices"
WHERE payment_status != "paid" AND due_date < date(today)
SORT due_date ASC
