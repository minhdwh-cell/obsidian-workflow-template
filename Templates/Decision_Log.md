---
template: decision
type: decision
id: <%* const d = tp.date.now("YYYYMMDD"); const r = Math.floor(Math.random()*9000)+1000; tR = `DEC-${d}-${r}` %>
date: <% tp.date.now("YYYY-MM-DD") %>
title: <% tp.user.prompt("Tóm tắt quyết định") %>
made_by: <% tp.user.prompt("Ai ra quyết định (team/role)") %>
context: <% tp.user.prompt("Nguồn / cuộc họp / ticket") %>
impact:
owner:
tags: [decision]
---
# Quyết định: <% tp.frontmatter.title %>

- Ngày: <% tp.frontmatter.date %>
- Ai: <% tp.frontmatter.made_by %>
- Context: <% tp.frontmatter.context %>
- Chi tiết / Lý do:
- Kế tiếp (actions):
