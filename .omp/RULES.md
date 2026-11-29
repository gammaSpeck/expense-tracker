# Code navigation

- To understand code (how something works, where it lives, how A reaches B, what an edit affects), call `mcp__codegraph_explore` first with a plain-language question or a symbol or file name. Treat the source it returns as already read; don't re-grep or re-read it.
- Use the `grep` tool (not shell `grep`) for exact strings and every-occurrence searches, and `lsp` for references and renames. Shell commands in `bash` still need the `rtk` prefix.
- If a CodeGraph reply starts with a ⚠️ stale-file banner, read the files it names directly.
