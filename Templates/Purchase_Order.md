---
template: purchase_order
type: purchase_order
id: <%* const d = tp.date.now("YYYYMMDD"); const r = Math.floor(Math.random()*9000)+1000; tR = `PO-${d}-${r}` %>
created: <% tp.date.now("YYYY-MM-DD") %>
status: draft
supplier: <% tp.user.prompt("Tên nhà cung cấp") %>
expected_receive: 
currency: USD
total: 0
responsible: <% tp.user.prompt("Người phụ trách") %>
---
# Purchase Order - <% tp.frontmatter.id %>

## Nhà cung cấp: <% tp.frontmatter.supplier %>
## Ngày: <% tp.frontmatter.created %>
## Line items
| product | sku | qty | unit_price | line_total |
|---|---:|---:|---:|---:|
| | | | | |

## Logistics
- ETA:
- Incoterms:
- Notes:
