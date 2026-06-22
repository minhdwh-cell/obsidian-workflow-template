TABLE product_name AS "Sản phẩm", sku AS "SKU", quantity AS "Tồn kho", reorder_level AS "Mức cảnh báo", (quantity - reorder_level) AS "Chênh lệch"
FROM "02_Products"
WHERE type = "product"
SORT quantity DESC
