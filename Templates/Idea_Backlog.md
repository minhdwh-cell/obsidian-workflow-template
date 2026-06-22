---
template: idea
type: idea
id: <%* const d = tp.date.now("YYYYMMDD"); const r = Math.floor(Math.random()*9000)+1000; tR = `IDEA-${d}-${r}` %>
date: <% tp.date.now("YYYY-MM-DD") %>
title: <% tp.user.prompt("Ý tưởng / phương án") %>
source: <% tp.user.prompt("Nguồn (ví dụ: meeting X / partner Y / self)") %>
status: backlog
priority: medium
owner:
related_project:
tags: [idea]
---
# <% tp.frontmatter.title %>

- Mô tả:
- Lợi ích:
- Rủi ro:
- Ghi chú:
