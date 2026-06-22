---
template: partner_interaction
type: partner_interaction
id: <%* const d = tp.date.now("YYYYMMDD"); const r = Math.floor(Math.random()*9000)+1000; tR = `PT-${d}-${r}` %>
date: <% tp.date.now("YYYY-MM-DD") %>
partner: <% tp.user.prompt("Tên đối tác / company") %>
contact: <% tp.user.prompt("Người liên hệ (email / phone)") %>
topic: <% tp.user.prompt("Chủ đề trao đổi") %>
outcome:
action_items: []
follow_up_date:
tags: [partner]
owner:
---
# Interaction with <% tp.frontmatter.partner %> — <% tp.frontmatter.date %>

## Nội dung
- 

## Kết quả / Outcome
- 

## Action items
- [ ] Người: @ — Due: YYYY-MM-DD — Mô tả — Source: [[<% tp.frontmatter.id %>]]
