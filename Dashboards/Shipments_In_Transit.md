TABLE id AS "Shipment", carrier, tracking, eta, status
FROM "05_Shipments"
WHERE status = "in_transit"
SORT eta ASC
