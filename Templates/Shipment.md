---
template: shipment
type: shipment
id: <%* const d = tp.date.now("YYYYMMDD"); const r = Math.floor(Math.random()*9000)+1000; tR = `SH-${d}-${r}` %>
created: <% tp.date.now("YYYY-MM-DD") %>
status: in_transit
carrier:
tracking:
eta:
related_order:
notes:
---
# Shipment <% tp.frontmatter.id %>

- Carrier: <% tp.frontmatter.carrier %>
- Tracking: <% tp.frontmatter.tracking %>
- ETA: <% tp.frontmatter.eta %>
- Related Order: <% tp.frontmatter.related_order %>
