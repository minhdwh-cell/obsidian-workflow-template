---
template: meeting_note
type: meeting
id: <%* const d = tp.date.now("YYYYMMDD"); const r = Math.floor(Math.random()*9000)+1000; tR = `MT-${d}-${r}` %>
date: <% tp.date.now("YYYY-MM-DD") %>
time: <% tp.date.now("HH:mm") %>
title: <% tp.user.prompt("Tiêu đề cuộc họp") %>
participants: <% tp.user.prompt("Danh sách participants (phân tách bằng dấu phẩy)") %>
organization: 
location: 
source: meeting
tags: [meeting]
summary: 
decisions: []
action_items: []
owner: <% tp.user.prompt("Người chủ trì / chịu trách nhiệm") %>
---
# <% tp.frontmatter.title %> — <% tp.frontmatter.date %>

## Agenda
- 

## Ghi chép
- 

## Quyết định (Decisions)
- [ ] (ghi quyết định, link tới note liên quan nếu có)

## Action items
- [ ] Người: @, Due: YYYY-MM-DD — Task: mô tả — Source: [[<% tp.frontmatter.id %>]]

## Ghi chú / Follow-up
- 
