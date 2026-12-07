## Project memory (TokenMax)

When the TokenMax tools are available (search_context, get_project_brief and the others):

- Before starting a task: call get_project_brief once, then search_context for the architecture and decisions related to it. Use what comes back to decide which files to read, then read the code locally. Do not load whole documents into the conversation when a search answers the question.
- Cite sources from results (path and section). Never save code, diffs or secrets in notes.
- After a task: call save_note with type decision for any non-obvious choice and why, and type todo for anything left open. Call report_outcome when a retrieval helped or misled.
- If results look stale (the reply says the index revision is behind the repository), say so and verify in the code.
- If the tools are not available, carry on with local files as usual.
