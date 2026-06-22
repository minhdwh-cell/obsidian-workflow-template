TABLE product_name AS "Sản phẩm", sku, quantity, reorder_level
FROM "02_Products"
WHERE quantity < reorder_level
SORT quantity ASC
