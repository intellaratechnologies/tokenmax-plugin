# TokenMax

**Spend fewer tokens on every AI coding session.** Every fresh context (a session start, each compaction) re-sends your
project's documents. TokenMax replaces that with a compact project memory that your assistant searches when it needs it, so
each fresh start costs fewer tokens.

How much you save depends on your project and how you work, so we do not promise a figure: your dashboard measures your own
saving against your sessions from before you installed TokenMax.

## Install

**In the assistant's panel inside an editor**, the `/plugin` commands below do not run: type `/plugins`, add the marketplace on the
**Marketplaces** tab, then install **TokenMax** on the **Plugins** tab. In a terminal, use the commands.

1. Start a free 14-day trial at **https://tokenmax.trovegen.com** (no card needed) and copy your key.
2. In your AI coding assistant:

   ```
   /plugin marketplace add <the TokenMax marketplace>
   /plugin install tokenmax@tokenmax
   ```

3. Paste the key when asked. That is all: TokenMax sets itself up for each repository you open.

Needs Node.js 18 or later.

## What it adds

- A short project brief at every session start and after every compaction.
- Tools your assistant uses instead of re-reading documents: `search_context`, `get_references`, `get_decisions`,
  `get_project_brief`, `save_note`, `report_outcome`, and `use_this_computer` (see below).
- A `project-memory` skill: when to search, cite and save notes.

Your saving (tokens, cost at each model's price, extra working time) is on your dashboard at tokenmax.trovegen.com.

## What it sends

Your repository's documents that you allow (by default `README.md`, `docs/**/*.md`, `adr/**/*.md`; change the list with a
`.devcontext.json` at the repository root), notes your assistant saves, and usage counts: token counts per session and model,
tool calls, timings. Never source code (it is removed from documents), prompts, answers or secrets (a document holding one is
refused).

## One person, one computer at a time

A subscription is for one person and works on one computer at a time. When another computer is using it, the session starts
with a one-line notice and goes on without TokenMax. It moves by itself once the other computer has been idle for 15 minutes;
to move it straight away, run `/tokenmax:use-here`, or release the other computer on your dashboard. The plugin keeps a random
identifier for this computer in `~/.devcontext/device.json`; only a one-way hash of it and the computer's name are sent.

## When the trial ends

The plugin pauses and your assistant shows a one-line notice with the address to subscribe. The assistant itself keeps working
as before. Subscribe and the same key works again; your project memory is kept.

TokenMax is an independent product of Intellara Technologies Private Limited, not affiliated with or endorsed by the makers of
any AI coding tool.
