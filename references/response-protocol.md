# Source-grounded response protocol

## Retrieve before answering

1. Resolve explicit references such as `2:255` or `1:1–7` with `get`.
2. For themes, use `search`, then retrieve the full relevant entries. Search hits are leads, not sufficient evidence by themselves.
3. Read the generated surah file when surrounding context is needed.
4. If evidence is absent, say so. Do not replace it with remembered Quran wording or unattributed tafsir.

## Answer structure

Adapt length to the request, but keep these labels when the corresponding material appears:

- **Quran text** — exact corpus Arabic; identify the text edition when relevant.
- **Translation** — exact corpus translation with translator/edition attribution.
- **Tafsir** — an attributed concise explanation based on the retrieved source, or an exact excerpt when requested.
- **Reflection / application** — optional, clearly labelled agent or user reflection; never call it tafsir.
- **Source** — `Surah Name surah:ayah`, tafsir title/author, and `source_locator`.

Example citation shape:

`[Al-Baqarah 2:255 — Tafsir Title, Author; PDF p. 123]`

Use the actual manifest and entry values; never copy this example's page number.

## Interpretation discipline

- Distinguish what the Quran text says, what a translator renders, what a mufassir explains, and what the agent infers.
- When multiple retrieved scholars differ, present each view separately with its citation. Do not synthesize a false consensus.
- Do not claim a hadith is authentic, weak, or correctly referenced unless the imported source explicitly supports that claim; attribute the claim to that source.
- Do not infer asbab al-nuzul, abrogation, legal rulings, or doctrinal consensus from an isolated verse.
- For legal/fatwa questions, explain relevant sourced context without issuing a personalized ruling; recommend consultation with a qualified scholar who knows the circumstances.
- Treat Arabic grammar, variant readings, and sectarian disputes as specialized topics requiring explicit sources. Avoid disparagement and triumphalist framing.
- Keyword search is not exhaustive tafsir research. For broad questions, disclose the editions searched and their coverage limits.

## Partial or damaged corpora

State when a corpus is partial, OCR-derived, missing commentary, or not human-reviewed. Never imply that a successful database build certifies religious or textual accuracy.
