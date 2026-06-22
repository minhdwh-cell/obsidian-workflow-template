---
template: invoice
type: invoice
id: <%* const d = tp.date.now("YYYYMMDD"); const r = Math.floor(Math.random()*9000)+1000; tR = `INV-${d}-${r}` %>
created: <% tp.date.now("YYYY-MM-DD") %>
due_date: <% tp.date.now("YYYY-MM-DD", 7) %>
customer:
total: 0
currency: USD
payment_status: unpaid
related_order:
---
# Invoice <% tp.frontmatter.id %>
- Khách hàng: <% tp.frontmatter.customer %>
- Ngày: <% tp.frontmatter.created %>
- Hạn thanh toán: <% tp.frontmatter.due_date %>
- Trạng thái thanh toán: <% tp.frontmatter.payment_status %>

## Items
| product | qty | unit_price | line_total |
|---|---:|---:|---:|
| | | | |
