---
name: project-memory
description: Use the TokenMax project memory before reading many files - when starting a task, when unsure how a part of this project works or why it was built that way, and after finishing a task with a non-obvious decision or open work.
---

# Project memory with TokenMax

The `tokenmax` tools hold this project's documents, decisions and notes. Searching them costs far less context than opening
whole documents, which is how TokenMax stretches the usage of the plan.

- **Starting a task:** call `get_project_brief` once (it is usually already in the conversation from the session start),
  then `search_context` with the topic of the task. Use the results to choose which files to read, then read the code.
- **Why was it built this way:** `get_decisions` with the topic.
- **Cite** the path and section a result came from.
- **After a task:** `save_note` with type `decision` for any non-obvious choice and why, and type `todo` for anything left
  open. Never put code, diffs or secrets in a note.
- **Feedback:** `report_outcome` when a result helped or misled.
- If a result says the index is behind the repository, say so and check the code.
- If a tool answers that the TokenMax trial or subscription has ended, tell the person once, with the address in the
  message, and carry on without the tools.
