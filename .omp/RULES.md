# Code navigation

- To understand code (how something works, where it lives, how A reaches B, what an edit affects), call `mcp__codegraph_explore` first with a plain-language question or a symbol or file name. Treat the source it returns as already read; don't re-grep or re-read it.
- Use `grep` for exact strings and every-occurrence searches, and `lsp` for references and renames.
- If a CodeGraph reply starts with a ⚠️ stale-file banner, read the files it names directly.
