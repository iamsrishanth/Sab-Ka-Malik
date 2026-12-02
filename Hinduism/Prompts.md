# Hinduism book acquisition prompt

Paste this prompt into an agent with web, filesystem, and subagent tools.

```text
Run this task from the repository root using web access and local filesystem tools. Read
`Hinduism/Hinduism.md` as a bibliographic checklist. Find and download each listed work in its
original language and in an attributable English translation. Save the results under
`Hinduism/Books/` and prepare the verified text for knowledge graph extraction and LLM
ingestion. Complete the downloads when the tools and source permissions allow. Report any
remaining access, rights, or OCR gaps.

Inventory and edition checks
- Read the raw Markdown because its list markers and formatting are escaped. Reconcile all 12
  sections and all 108 individually numbered Muktika Upanishads. Index named works inside
  examples and parentheses, both Shukla and Krishna Yajurveda branches, and the four Kalpa sutra
  families as collection entries. Give named constituents their own entries and record the scope
  you can substantiate for open-ended collections.
- Verify the language, script, and recension or shakha when applicable. Use Vedic or Classical
  Sanskrit as evidenced by the edition. Check regional titles individually, including Awadhi
  Ramcharitmanas, Tamil Tirumurai, Nalayira Divya Prabandham and Tirukkural, and Marathi
  Jnaneshwari. Preserve original script and diacritics. Record transliterations such as IAST as
  alternate representations.
- Keep Shiva Purana and Vayu Purana as separate alternatives, Vamana Purana and Vamana Upapurana
  distinct, and Atmabodha separate from Atmabodha Upanishad. Link the Bhagavad Gita and
  Harivamsa to the Mahabharata and Devi Mahatmyam (Durga Saptashati) to the Markandeya Purana.
  Preserve the source’s own locators, such as mandala, sukta, mantra, parva, kanda, adhyaya,
  shloka, or anthology component.

Parallel book acquisition
- Coordinate from the repository root. Assign stable work IDs before dispatch and queue small,
  nonoverlapping batches. Assign both language roles to each work batch. Workers can search the
  two roles concurrently. Start alignment when both editions and their recension and mantra,
  shloka, or section references have been verified.
- Spawn independent batches at the same time with the host's native subagent tools, up to its
  worker limit. Refill open slots as results arrive. Give workers their assigned work IDs and
  language roles, existing edition records, and the search, preparation, and output rules below.
  Workers search, verify, and download their assigned files end to end. They can start a download
  as soon as the edition and permission to download are verified.
- Open the relevant installed skills before use. Apply a catalog or archival research skill for
  search when available, otherwise use the web tools with publisher, library, and archive
  catalogs. Apply `pdf:pdf` for PDF extraction and rendered-page checks when available. Use an
  installed OCR skill or local OCR tools with the correct language and script settings for
  scans. Queue verified scans for OCR as they arrive while other workers continue acquisition.
- Use an installed text-alignment or structured-data skill if available. Otherwise compare
  structural references and passage content with local text tools. Retain each verified language
  edition when it has no match.
- Give shared editions, anthologies, or bilingual files one download owner. Identify shared
  files by catalog edition and asset or volume ID where available. Other workers reference the
  owner's file and supply the relevant component locators.
- Each worker writes to a private staging directory under the religion's folder.
  Use `Books/.staging/<run_id>/<batch_id>/<attempt_id>/` for each attempt. Have workers return a
  `result.json` with work and edition IDs, language coverage and gaps, evidence URLs, rights
  records, staged paths and SHA-256 hashes, and paths to any segment or alignment JSONL shards.
- Only the coordinator publishes validated files and updates the shared indexes and JSONL after
  each verified batch. Write validated temporary files and use atomic replacement. Merge by
  stable IDs, rewrite staged paths to final relative paths, and deduplicate identical files by
  hash while retaining each edition and rights record.
- Respect archive rate limits across workers. Retry transient failures with bounded backoff and
  any retry delay the source specifies. Resume interrupted batches from verified checkpoints.
  Try alternate sources for actionable gaps and record confirmed blockers. If subagent tools are
  absent, use bounded parallel local jobs where supported and report the execution mode.

Search and preparation
- Seek original-language editions and attributable English translations independently. Prefer
  complete editions in structured UTF-8, XML, EPUB, or a verified PDF text layer. Use complete
  library or institutional scans when suitable digital text is unavailable. Download each
  usable side as it is verified, even if its counterpart is missing.
- Start with scholarly e-text repositories and institutional editions that document the text,
  editor, and terms. Use anthology contents to verify every individual Upanishad or other
  component before assigning coverage. Search separately for English translations of
  lesser-known Agamas, Tantras, and Upapuranas.
- Verify downloadable files against the edition record. Prefer public-domain editions and
  sources with explicit reuse terms. Record rights evidence for each edition and file when terms
  differ. Assess download, OCR and transformation, knowledge graph extraction, LLM training,
  retrieval and indexing, and redistribution independently. Record restrictions and unknowns.
  Filter each downstream use by its own permission.
- Preserve authorized source files as downloaded. Extract trustworthy text from the native text
  layer or run OCR on scans with the appropriate language and script settings. Save UTF-8 .txt
  files in reading order, preserving the source script, diacritics, and citation labels. Keep
  commentary and footnotes identifiable. Label image-only files and unreliable extractions as
  pending review.
- Verify the edition and volume sequence from title pages and check actual contents against the
  table of contents. Sample the opening, middle, and end of every volume and inspect complex
  layouts and citation boundaries. Compare extracted text with rendered pages. Record missing
  or illegible pages and the OCR engine and language settings when you run OCR. Save a searchable
  PDF derivative of scans in the edition’s `text` directory where permitted and useful.
- For scan quality checks, inspect Sanskrit conjuncts, Vedic accent marks, regional-script
  characters, verse numerals, and interlinear commentary. Record precise fragment coverage.
- Pair editions at the recension and section level. Match mantra or shloka identifiers where
  available and check whether an English rendering is a full translation, a selection, or
  translation with commentary. Verify anthology component boundaries before pairing passages.
- Write `alignments.jsonl` under `Hinduism/Books/` with one record per verified match. Include
  `work_id`, `original_segment_ids`, `english_segment_ids`, `relation` (`one_to_one`,
  `one_to_many`, `many_to_one`, or `many_to_many`), and `evidence`. Record unmatched ranges in
  the manifest. Inspect sample pairs by content as well as labels before accepting the mapping.

Corpus files and title index
- Use stable work and edition IDs. Save source files under
  `source/<role>/<work_id>/<edition_id>/` and text under `text/<role>/<work_id>/<edition_id>/`,
  relative to `Hinduism/Books/`. Use `original` and `english` as the roles. Include volume
  numbers in filenames as needed. Refer to shared anthology or bilingual files from each
  applicable work or role record.
- Write `index.md` with one row per work and its inventory section, title and aliases,
  original-language and English coverage, OCR or text readiness, and relative links to local
  files and component ranges.
- Write `manifest.json` with `works` and `editions` arrays. Each work has `work_id`, `title`,
  `aliases`, `input_ref`, `related_works` with typed links such as `part_of` or `related_to`,
  and `coverage` keyed by `original` and `english`. Each coverage entry has `status`
  (`complete`, `partial`, `missing`, or `unavailable`), `edition_ids`, and `gaps`. Each edition
  has `edition_id`, work and role coverage with locators, language and script, version and
  volume details, credited people and roles, catalog and download URLs, relative paths and
  SHA-256 per file, text quality or OCR status, and `rights` with evidence URLs and a status
  (`allowed`, `restricted`, or `unclear`) for each use.
- Write `segments.jsonl` as UTF-8 with one citation-ready unit per line. Include `segment_id`,
  `work_id`, `edition_id`, `language`, `locator`, `source_file`, `source_page` when applicable,
  and `text`. Use the finest verified citation boundary. Preserve the printed page label and
  file page number when both are available. Include usable text with documented permission for
  at least one intended use and trace it to the applicable rights record via `edition_id` and
  `source_file`.

Completion checks
Checkpoint the index and manifest as each group of titles finishes. Reconcile every numbered
entry and named component. Verify that local paths resolve, hashes match, JSON and JSONL parse,
and segments and any alignments resolve to their referenced records. Verify full coverage
separately for each language. Record blockers such as access limits, unclear rights, partial
editions, and pending OCR. Reuse matching files and preserve distinct editions on reruns. Report
counts by language and status and summarize gaps with evidence.
```
