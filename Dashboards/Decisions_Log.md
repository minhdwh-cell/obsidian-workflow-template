TABLE id AS "ID", date AS "Ngày", title AS "Tiêu đề", made_by AS "Ai", impact AS "Impact", file.link AS "Source"
FROM "Templates", "09_SOPs", "00_Inbox"
WHERE type = "decision" OR contains(tags, "decision")
SORT date DESC
