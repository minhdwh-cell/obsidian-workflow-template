---
template: sales_order
type: sales_order
id: <%* const d = tp.date.now("YYYYMMDD"); const r = Math.floor(Math.random()*9000)+1000; tR = `SO-${d}-${r}` %>
created: <% tp.date.now("YYYY-MM-DD") %>
status: draft
customer: <% tp.user.prompt("Tên khách hàng") %>
currency: USD
total: 0
responsible: <% tp.user.prompt("Người phụ trách") %>
---
# Sales Order - <% tp.frontmatter.id %>

## Thông tin chung
- Khách hàng: <% tp.frontmatter.customer %>
- Ngày tạo: <% tp.frontmatter.created %>
- Trạng thái: <% tp.frontmatter.status %>
- Người phụ trách: <% tp.frontmatter.responsible %>

## Line items
| product | sku | qty | unit_price | line_total |
|---|---:|---:|---:|---:|
| | | | | |

## Shipping / Logistics
- Incoterms:
- Carrier:
- Tracking:

## Ghi chú
- 
