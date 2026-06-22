---
template: product
type: product
sku: <% tp.user.prompt("SKU") %>
product_name: <% tp.user.prompt("Tên sản phẩm") %>
category: 
unit: pcs
quantity: 0
reorder_level: 10
price_cost: 0
price_sale: 0
supplier: 
warehouse: Main
tags: []
---
# <% tp.frontmatter.product_name %> (<% tp.frontmatter.sku %>)

- SKU: <% tp.frontmatter.sku %>
- Mô tả:
- Giá vốn: <% tp.frontmatter.price_cost %>
- Giá bán: <% tp.frontmatter.price_sale %>
- Tồn kho: <% tp.frontmatter.quantity %>
- Mức cảnh báo: <% tp.frontmatter.reorder_level %>
