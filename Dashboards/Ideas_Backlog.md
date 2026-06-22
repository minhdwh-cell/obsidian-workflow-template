TABLE id, date, title, status, priority, owner, related_project
FROM "Templates","01_References"
WHERE type = "idea" OR contains(tags, "idea")
SORT priority DESC, date ASC
