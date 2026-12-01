# PDF import workflow

Use this workflow for a Quran PDF containing tafsir/tafseer. The importer deliberately requires agent-assisted segmentation: PDF layouts vary too much for a trustworthy universal automatic parser.

## 1. Identify the edition and usage rights

Record the Quran text edition, translation, tafsir title, tafsir author, language, publisher, and PDF hash. Keep `redistribution` as `private` unless the source license explicitly permits the intended public sharing. A freely downloadable PDF is not automatically open-licensed.

Do not silently replace the user's requested tafsir with another work. If the PDF is scanned, run OCR before import and proofread Arabic and references against page images; OCR confidence alone is not verification.

## 2. Extract locally

From the skill root:

```bash
python3 scripts/quran_tafsir.py extract "/path/to/quran-tafsir.pdf" --workdir work/quran-import
```

`extract` tries the installed `book-to-skill` CLI first, then `pdftotext`, then `pypdf`. It writes:

- `full_text.txt` — extracted text with page breaks;
- `pages/0001.txt`, etc. — page-scoped text for bounded reading and citations;
- `metadata.json` — engine, page counts, source SHA-256, and warnings;
- `source.template.json` — manifest template tied to the PDF hash.

Inspect `metadata.json` and several page files. Confirm the filename, expected language/edition, and readable Arabic. If extraction is empty or severely damaged, stop and request OCR or a better PDF instead of inventing text.

## 3. Create source metadata

Copy the template to `corpus/source.json` and complete every required field. Read [corpus-schema.md](corpus-schema.md). Keep the original PDF outside the public repository unless its license permits redistribution.

## 4. Segment one surah at a time

Read page files around the target surah rather than loading the whole book. Create `corpus/entries.jsonl` with one JSON object per line.

- Use canonical surah numbers 1–114 and the expected ayah counts.
- Use `ayah_end` only when the source itself comments on a contiguous range together.
- Copy `quran_ar` exactly from the verified source. Put a translator's wording in `translation`, not in `quran_ar` or `tafsir`.
- Copy the relevant tafsir into `tafsir`; do not paraphrase it during import. If the source groups several ayahs, keep that grouped commentary in one entry.
- Add a precise `source_locator`, normally `PDF p. N` or `PDF pp. N–M`. Use printed page numbers only when the PDF page mapping is known; otherwise use the PDF viewer page number and say so.
- Remove repeated running headers, footers, and page-number artifacts. Do not remove footnotes or parenthetical source references that belong to the tafsir.
- If commentary is absent, set `tafsir` to an empty string and `tafsir_status` to `missing-in-source`. Never write likely commentary from memory.

For a large book, save reviewed surah batches as separate JSONL files and concatenate them in surah/ayah order. Run `validate --allow-partial` after each batch so mistakes stay local.

## 5. Verify against the source

Automated coverage checks do not prove textual accuracy. Compare at minimum:

- the first and last entry of every reviewed batch;
- one beginning, middle, and final surah;
- entries spanning a page boundary;
- grouped ayah commentary;
- Arabic diacritics, verse numbering, translator attribution, and tafsir headings;
- locators against the actual PDF pages.

Have a qualified human reviewer check the final corpus before treating it as an authoritative religious reference.

## 6. Validate and build

```bash
python3 scripts/quran_tafsir.py validate --manifest corpus/source.json --entries corpus/entries.jsonl
python3 scripts/quran_tafsir.py build --manifest corpus/source.json --entries corpus/entries.jsonl
python3 scripts/quran_tafsir.py status
```

Build creates `corpus/quran_tafsir.sqlite3`, `references/surah-index.md`, and on-demand `references/surahs/*.md`. Do not package or publish the corpus until the redistribution setting and source license allow it.
