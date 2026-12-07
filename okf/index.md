---
okf_version: "0.3"
title: search-reddit-button knowledge
description: Durable knowledge for the userscript that toggles site:reddit.com on search results pages.
---

# search-reddit-button knowledge

Repository-local durable knowledge lives in this plain Markdown bundle.

- Keep this index lean; link focused notes for verified facts, decisions, gotchas, and reproducible checks.
- Keep source context and uncertainty with each note; never store secrets or full transcripts.
- Preserve existing notes and link historical documentation rather than moving or deleting it.
- Auto-memory should contain only short pointers to this index and active context.
- Shared workspace guidance and cross-repository navigation live in C:/ws/okf/index.md.

## Topics

- [architecture](architecture.md) - how the script finds the query, toggles it, and injects the button.
- [commands](commands.md) - checks you can run and their healthy output.
- [decisions](decisions.md) - design choices visible in the code.
