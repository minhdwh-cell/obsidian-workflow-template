TABLE file.link as "Source", task.text as "Task", task.due as "Due", task.completed as "Done", task.tags as "Tags"
FROM ""
WHERE contains(file.tags, "meeting") OR contains(file.tags, "partner") OR contains(file.tags, "idea")
FLATTEN file.tasks as task
WHERE task.completed = false
SORT task.due ASC
