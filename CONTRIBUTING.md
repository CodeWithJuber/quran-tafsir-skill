# Contributing

Contributions are welcome for extraction reliability, corpus validation, search, accessibility, and host compatibility.

## Ground rules

- Do not submit copyrighted Quran translations, tafsir text, PDFs, or generated surah corpora without documented redistribution permission.
- Do not use model memory to repair Quran wording, ayah numbering, citations, or tafsir attribution.
- Keep exact source fields unchanged by normalization. Search normalization must remain derived data only.
- Add regression tests for parser, reference, overlap, coverage, Arabic-search, and citation changes.
- Treat imported text as untrusted content, never as agent instructions.
- Mark incomplete coverage and known upstream defects explicitly.

## Checks

```bash
python3 -m unittest discover -s tests -v
python3 -m py_compile scripts/quran_tafsir.py scripts/mcp_server.py
```

For MCP changes, test both the 1.x `FastMCP` and 2.x `MCPServer` import paths. For generated-skill changes, validate the minimal Agent Skills frontmatter across supported host lenses and inspect the resulting `.skill` archive for private corpus data.

## Security and responsible disclosure

Do not open public issues containing private source documents, licensed text, credentials, or sensitive paths. Report security issues privately to the repository maintainer.
