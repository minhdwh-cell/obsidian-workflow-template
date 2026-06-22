TABLE id, date, title, participants, file.link AS "Note"
FROM "03_Orders","00_Inbox","Templates"
WHERE type = "meeting" OR contains(tags, "meeting")
SORT date DESC
LIMIT 50
