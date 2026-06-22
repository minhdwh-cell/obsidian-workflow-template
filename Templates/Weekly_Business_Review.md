---
template: weekly_review
type: review
week_of: <% tp.date.now("GGGG-[W]WW") %>
owner: <% tp.user.prompt("Người chịu trách nhiệm") %>
---
# Weekly Business Review - Tuần <% tp.frontmatter.week_of %>

## Tổng quan
- Doanh thu tuần:
- Đơn hàng mới:
- Issues / blockers:

## KPI dashboard (tự động từ Dataview)
```dataview
TABLE sum(rows.total) as "Tổng doanh thu (tuần)"
FROM "04_Invoices"
WHERE date >= date(<% tp.date.now("YYYY-MM-DD", -7) %>)
```

## Công việc tuần sau
- [ ] 
