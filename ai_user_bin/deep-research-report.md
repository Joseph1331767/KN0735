```md
# LLM-Powered Obsidian Vault Compiler Spec

Date: 2026-02-08 (America/Detroit)  
Target output: an Obsidian-compatible vault consisting only of Markdown notes and linked assets  
Core principle: LLMs plan; deterministic code applies edits

This document compiles the full desired feature set (in vivid detail) and the implementation protocols we have defined so far, including vault structure, line-ID addressing, LLM stage prompts, deterministic patching rules, and UI behaviors.

## Vision and core invariants

This software is an “advanced note maker” that ingests essentially any user-provided content (single files, groups of files, and zipped collections), converts it into a structured Obsidian vault, and then uses LLM reasoning to discover concepts and relationships while keeping the final edits deterministic, debuggable, and safe.

Non-negotiable invariants:

- The exported vault contains only:
  - `.md` notes
  - linked assets (images, audio, video, PDFs, etc.)
  - standard Obsidian config artifacts that Obsidian itself creates (e.g., `.obsidian/`) are acceptable but not required to be shipped by us.
- LLMs NEVER directly rewrite user-visible notes. LLMs output plans/instructions; deterministic code applies changes.
- Every user-visible note line is addressable with a stable ID so LLM outputs can reference exact locations.
- The user may modify user-visible notes freely; the system must avoid destructive overwrites.
- Headless library and UI must remain fully isolated:
  - Library: pure pipeline + deterministic transforms + optional LLM provider interface.
  - UI: key management, viewing, hover, context menus, “generate” controls.

Terminology used in this spec:

- “Vault”: the exported folder the user opens in Obsidian.
- “Raw”: converted baseline notes, line-locked, immutable reference.
- “Linked”: user-visible notes with inserted wiki links and generated content.
- “Internal (vault)”: readable `.md` protocol and index notes used by the system, stored inside the vault.
- “Runtime internal state”: LLM JSON, caches, logs, retry state stored outside the vault (browser IndexedDB/local storage, or app cache directory), never exported unless explicitly requested for debugging.

## Vault structure and naming protocol

The vault root folder is named deterministically using a generated vault title derived from input (e.g., top-level zip name, project name prompt, or inferred topic). The root name must be filesystem-safe and Obsidian-friendly.

Vault layout:

- `<VaultRoot>/raw/`
  - Canonical converted notes with stable line IDs.
  - Treated as immutable once generated (regenerate by rebuilding the vault, not by patching in place).
- `<VaultRoot>/assets/`
  - Extracted attachments referenced by notes (images, etc.).
  - Organized by source file ID to avoid collisions.
- `<VaultRoot>/linked/`
  - User-visible notes.
  - Initially produced as a copy of `raw/`, then deterministically patched to insert links and append generated content.
  - Only this folder is intended to be read/edited day-to-day.
- `<VaultRoot>/internal/`
  - Readable `.md` system notes (no JSON) that help the vault be self-contained and UI features work offline.
  - Contains: future-links list, link hover summaries, and audit logs in Markdown form.

File naming rules (applied consistently to `raw/` and `linked/`):

- Replace forbidden filename characters with `-`: `/ \ : * ? " < > |`
- Collapse repeated whitespace and repeated dashes
- Trim leading/trailing spaces and dots
- Enforce a reasonable max length (e.g., 120 characters) with deterministic truncation
- Avoid Windows reserved names (CON, PRN, AUX, NUL, COM1… LPT1…) by adding a suffix like `-note`

A note has two identifiers:

- `obsidian_title`: the visible title / filename stem (e.g., `Clean Title`)
- `internal_name`: a stable internal handle (e.g., `SRC_00042`) used by the pipeline and placed in frontmatter to enable robust mapping even if titles change later

Frontmatter convention for notes in `raw/` and `linked/`:

```md
---
internal_name: SRC_00042
source_origin: "zip://archive.zip/path/to/original.docx"
ingested_at: 2026-02-08
---
```

The `source_origin` is a provenance string for humans; the pipeline treats it as informational.

## Line addressing, conversion, and asset protocol

### Line IDs: stable “line numbers” that never drift

We will not rely on ephemeral line-number indices (e.g., “line 173”) because those drift as soon as any newline is inserted or reflowed.

Instead, every semantic line ends with a stable ID using Obsidian block-ID style:

```md
This is one semantic unit of text. ^L000173
```

Protocol rules:

- Each semantic unit is kept on a single physical line.
- Each line ends with exactly one block ID in this format: `^L` followed by 6 digits, zero padded.
- IDs are sequential within a file and stable once generated.
- Deterministic patching MUST preserve these IDs.
- Patching MUST NOT insert newlines into an existing semantic line.

This gives two major benefits:

- Deterministic patching can address a line by searching for `^L######`.
- Obsidian can deep-link to exact blocks if desired (future feature), enabling links like `[[Note#^L000173]]`.

### Conversion protocol: “any file in, markdown out”

Ingestion supports:

- Single files, multiple files, folders
- Zipped archives (including nested folders)
- Heterogeneous types

Conversion goals:

- Convert every input file to a `.md` note in `raw/` unless it is best treated as an attachment.
- If the content is not natively “LLM-readable” (binary or complex), convert it into readable Markdown plus extracted assets.
- Preserve as much structure as possible (headings, lists, tables) but never reflow paragraphs after line-ID assignment.

Conversion outcomes by type:

- Textual formats (txt, md, csv, json, xml, yaml, code): convert to Markdown with minimal transformation.
- Office docs (docx, pptx, xlsx):
  - Extract text into Markdown.
  - For slides/sheets, represent each slide/sheet region as separate sections.
  - Extract embedded images and store in `assets/`.
- PDFs:
  - Extract text into Markdown with page/section markers.
  - Extract embedded images if feasible; otherwise store the PDF in `assets/` and link to it.
- Images:
  - Store in `assets/`.
  - Create a stub `.md` in `raw/` referencing the image and any extracted metadata (size, filename, optional OCR result if enabled).
- Audio/video:
  - Store in `assets/`.
  - Optionally generate transcript into Markdown if transcription is enabled.
- Unknown/binary files:
  - Store the binary in `assets/`.
  - Create a `.md` stub describing it and linking the binary.

### Asset protocol

Assets are stored under:

- `assets/<internal_name>/...`

Examples:

- `assets/SRC_00042/img_0001.webp`
- `assets/SRC_00042/original.pdf`

In Markdown, assets are referenced using Obsidian embeds when embeddable:

```md
![[assets/SRC_00042/img_0001.webp]] ^L000210
```

And standard links when not embeddable:

```md
[[assets/SRC_00042/original.pdf]] ^L000211
```

If conversion requires placeholders for non-text content inside the converted text, we use deterministic inline markers (human-readable) coupled with the asset embed:

```md
Diagram reference: ![[assets/SRC_00042/img_0004.webp]] (asset:IMG_0004) ^L000312
```

The string `(asset:IMG_0004)` is optional but helpful for audit/debug; it must remain stable if used.

## LLM orchestration, prompts, and output contracts

LLM usage is staged. The LLM reads `raw/` (analysis) and produces internal structures (often JSON) that are never exported. The deterministic engine then patches `linked/`. A second pass re-checks and refines.

Key idea: “planner vs editor”

- LLM is the planner:
  - identifies concepts
  - proposes links and future links
  - proposes summaries and generation content
- Deterministic engine is the editor:
  - inserts `[[wikilinks]]`
  - appends generated sections at anchors
  - preserves line IDs and user edits

### System prompt (base policy)

This is the base system message for all LLM calls (verbatim template):

```text
You are a planning engine for building and refining an Obsidian-style Markdown vault.

Hard rules:
- Never rewrite or reformat the source note content. You may only reference it by (note internal_name, line_id) and by exact substrings that appear verbatim on that line.
- When you propose a link insertion, you must provide:
  (internal_name, line_id, match_text, occurrence_index, target_title, display_text).
  match_text must appear verbatim in the addressed line.
- If uncertain, reduce confidence or omit the insertion rather than guessing.
- Any “reason” fields must be <= 100 characters.
- Output must match the requested output format exactly.
```

We use conditional injections based on file type and stage. These are prepended to the user prompt.

Example conditional injections:

- Code-heavy source:

```text
INJECTION: This is source code. Only propose concepts for major modules/APIs/classes.
Avoid linking every identifier. Avoid linking inside code blocks.
```

- Legal text:

```text
INJECTION: This is legal text. Prefer defined terms, parties, obligations, clause names.
Avoid speculative interpretations.
```

### Stage one: per-file analysis and concept harvesting

Input: one `raw/<Title>.md` note.

Output (runtime internal, not exported): JSON is allowed and recommended here for strict parsing and validation.

Stage-one output requirement:

- Assign or confirm:
  - internal_name
  - obsidian_title
- Produce:
  - compressed notes (very concise)
  - concept candidates with short reasons (<=100 chars)
  - evidence references to exact line IDs plus exact match_text strings

Stage-one user prompt template:

```text
Read this source Markdown. Each line ends with a stable block ID like ^L000173.

Return a per-file analysis containing:
- internal_name
- obsidian_title (Obsidian-safe)
- compressed_notes (very concise)
- concept_candidates: each has
  - concept_title
  - reason (<=100 chars)
  - evidence: (line_id, match_text) where match_text appears verbatim on that line.

SOURCE:
{raw_note_markdown}
```

Recommended stage-one JSON shape (runtime only; never written into the vault unless debug mode exports internal state):

- `internal_name`
- `obsidian_title`
- `compressed_notes`
- `concept_candidates[]` with `concept_title`, `reason`, `evidence[]`

### Stage two: global linking plan

Input: all stage-one results.

Output: a link insertion plan + future links list (runtime internal). JSON allowed internally.

This stage resolves:

- canonical titles for concepts
- aliases/surface forms
- which occurrences to link and where
- “future links”: concepts that should become notes but do not currently exist

Stage-two user prompt template:

```text
You are given per-file concept candidates with evidence.

Build a global link insertion plan:
Each insertion must specify:
(internal_name, line_id, match_text, occurrence_index, target_title, display_text).

Also produce future_links: concepts that do not yet have notes.

Constraints:
- match_text must be copied verbatim from evidence.
- occurrence_index is 0-based for the specific addressed line.
- Avoid insertions inside existing links or code spans.

INPUT_ANALYSES:
{all_stage_one_results}
```

### Deterministic application: insert links into linked/

Link insertion is carried out by deterministic code, not by the LLM.

High-level behavior:

- If `linked/<Title>.md` does not exist yet, create it by copying `raw/<Title>.md`.
- Apply insertions line-by-line using line IDs and exact match-text searching.
- Never add or remove lines; never reflow text; preserve `^L######`.

### Stage three: second pass refinement and sanity-check

Purpose:

- Catch missing concepts
- Catch missed link opportunities
- Detect title collisions and alias conflicts
- Detect overlinking and “spam links”
- Confirm that deterministic patching did what the plan intended

Input:

- The patched `linked/` notes (or excerpts from them)
- Prior stage-one and stage-two outputs

Output:

- additional insertions
- removals (if something is clearly wrong)
- conflict notes

Stage-three prompt template:

```text
Second pass refinement.

Given:
- linked notes (with inserted links)
- previous analyses and link plan results

Return:
- additional_insertions
- removals (only when clearly incorrect)
- conflicts (duplicates, ambiguous titles, alias collisions)

Rules:
- Do not suggest rewriting text.
- Only propose deterministic insertions/removals by line_id and match_text.

INPUT:
{linked_notes_or_excerpts}
{previous_stage_outputs}
```

### Stage four: hover summaries and link-info

We maintain a readable vault-resident file for hover previews:

- `internal/link-info.md`

This file is generated/updated by deterministic code using LLM-produced summaries, but it must be structured for atomic updates.

Block protocol:

- Each concept summary occupies a replaceable block bounded by HTML comments.

Example entry:

```md
<!--BEGIN:CONCEPT:Discounted Cash Flow-->
## Discounted Cash Flow
one_liner:: Valuation method estimating today’s value of future cash flows.
aliases:: DCF
related:: [[Net Present Value]], [[WACC]]
sources:: SRC_00042@L000120
<!--END:CONCEPT:Discounted Cash Flow-->
```

Atomic update protocol:

- To update one concept:
  - find matching `BEGIN/END` markers
  - replace the interior
  - preserve everything else

### Stage five: “Generate” a missing note from a dead-end link

User story:

- A link appears in `linked/` but there is no note to link to (dead-end / future link).
- The UI displays it in a distinct style (e.g., darker color).
- The user clicks it and chooses “Generate”.

Generation options in UI:

- Generation length: low / mid / high
- Allow links within the generation: yes/no
- Output mode:
  - create an entirely new `.md` file
  - append as a new section to an existing note (selected target note + selected insertion point)
- Optional prompt box for user guidance (“prompt test box”)

Generation behavior:

- If creating a new note:
  - Create `linked/<Concept Title>.md` (or `linked/topics/<Concept Title>.md` if we later decide to nest; for now, keep it in `linked/` to match the simple folder plan).
- If appending to an existing note:
  - Deterministic engine inserts a generated section bounded by markers:

```md
<!--BEGIN:GENERATED:Net Present Value:v1-->
## Net Present Value
...generated content...
<!--END:GENERATED:Net Present Value:v1-->
```

This ensures the generated segment can later be:
- replaced
- removed
- diffed
without touching user-authored text.

Generation prompt template:

```text
Generate an Obsidian Markdown note or section for the target concept.

Settings:
- length: low|mid|high
- allow_links: true|false
- mode: new_file|append_section
- optional_user_prompt: "{user_text_or_empty}"

Rules:
- Do not rewrite existing target notes unless mode=append_section and only within a bounded generated block.
- If you do not know something, state it as unknown.
- If you speculate, label it "Hypothesis".

Context provided:
- excerpts from raw/ and linked/ that mention the concept
- related concept titles already present
- any existing hover summary if present

OUTPUT:
Return ONLY Markdown content appropriate to the selected mode.
```

### Stage six: right-click “Make link” workflow

User story:

- User right-clicks any word/phrase in a `linked/` note and chooses “Make link”.

Deterministic-first behavior (no LLM required for most cases):

1. Extract selected text as `selection`.
2. Normalize selection for matching:
   - trim
   - collapse internal whitespace
3. Determine if `selection` matches an existing note title:
   - Exact title match (case-insensitive) against current `linked/` filenames.
   - If no title match, attempt alias match using `internal/link-info.md` alias lines if present.
4. If a single match is found:
   - Insert `[[Target]]` or `[[Target|selection]]` deterministically at selection span.
5. If no match exists:
   - Insert `[[selection]]` (creating a “future link”).
   - Add a “future link” record into `internal/future-links.md` (Markdown file) using deterministic append (see below).
6. If multiple matches exist:
   - UI presents a disambiguation menu (no LLM necessary).
   - Optional LLM resolution can be offered as “Suggest best match”, not required.

Future link registry in vault:

- `internal/future-links.md`

Format is fully readable and parseable (Markdown list or a fenced block). Recommendation: fenced block for deterministic parsing:

```md
# Future Links

```FUTURE
title<TAB>aliases(comma)<TAB>seed_reason<TAB>first_seen
Net Present Value<TAB>NPV<TAB>Referenced but no note exists<TAB>SRC_00042@L000133
```
```

The deterministic append protocol:

- Replace the `FUTURE` block entirely using read-parse-update-write:
  - parse existing rows
  - insert/update the row for `title`
  - write rows sorted by title (optional)
  - preserve the fenced block wrapper

## Deterministic patch engine protocols

The deterministic patch engine is the heart of correctness. It takes LLM plans and applies them mechanically with tight constraints that protect note integrity and user edits.

### Link insertion algorithm

Given an insertion record:
- `internal_name`
- `line_id` (like `L000173`, addressed as `^L000173`)
- `match_text` (verbatim substring expected on that line)
- `occurrence_index` (0-based)
- `target_title`
- `display_text` (can be equal to match_text)

Procedure:

1. Resolve `internal_name` to the target note path:
   - Use frontmatter mapping in `linked/` notes:
     - scan frontmatter `internal_name: ...`
     - or maintain a runtime mapping cache outside vault
2. Walk the file line-by-line to locate the addressed line:
   - find the line that ends with `^L######` matching the target.
3. Validate the line contains `match_text`.
   - If not found, log a failure (do not guess).
4. Find the `occurrence_index`-th occurrence of `match_text` in that line.
5. Determine whether the occurrence is in a “forbidden span”:
   - inside an existing `[[...]]` wikilink
   - inside inline code spans delimited by backticks
   - optionally inside URLs
   - inside fenced code blocks:
     - patcher must track fenced-block state across lines and skip insertions in fenced regions
6. If forbidden, skip and log a conflict for second-pass review.
7. Replace exactly that span:
   - If `display_text` is empty or equals `target_title` and equals the matched text case, use `[[target_title]]`
   - Otherwise use `[[target_title|display_text]]`
8. Preserve:
   - all other characters on the line
   - the trailing `^L######` block ID
9. Write file with minimal diff and stable line endings.

### Non-destructive editing rule for linked/

The patch engine MUST NOT:

- rewrite paragraphs
- reflow markdown
- normalize whitespace except where required to insert the link syntax
- delete user-authored content
- reorder sections

“Allowed edits” in `linked/`:

- inserting `[[wikilinks]]` within a line
- inserting or replacing bounded generated blocks (BEGIN/END markers)
- appending new sections at explicit anchors or file end
- adding/updating frontmatter keys if done deterministically and idempotently

### Audit and debugging

Because internal runtime plans may be JSON that is not exported, the vault still needs a human-readable audit trail inside `internal/`.

We maintain:

- `internal/audit-log.md`

This file records:

- ingestion build id (timestamp)
- counts (files converted, assets extracted, links inserted)
- link insertion errors (missing match_text, forbidden span conflicts)
- generation actions (which dead link was generated, where it was placed)

Example log entry:

```md
## 2026-02-08T14:32:11-05:00 build
- Converted: 42 files
- Assets: 109
- Linked insertions applied: 1,284
- Skipped (forbidden spans): 37
- Failed (match not found): 12
```

This keeps the vault understandable without exposing internal JSON.

## UI behaviors and headless library separation

The system consists of two strictly separated components:

### Headless library responsibilities

The library is UI-agnostic and accepts:

- input files (and zipped archives)
- settings (conversion options, linking density, generation limits)
- an LLM provider interface that the host supplies (user’s API key and endpoint)
- a storage interface for runtime internal state (in-memory, IndexedDB, filesystem cache)

Library outputs:

- the Obsidian vault folder tree:
  - raw/
  - assets/
  - linked/
  - internal/
- plus in-memory success/failure diagnostics returned to the UI

The library must be usable in multiple hosts:
- browser (Web Worker)
- desktop
- server (optional)

### UI responsibilities

The UI provides:

- file upload / drag-drop
- progress reporting (per file conversion, per LLM stage, per patch pass)
- vault browser view of `linked/`
- context menu actions on selected text:
  - “Make link”
  - “Make future link”
- dead-link click action:
  - “Generate”
  - generation settings panel:
    - length low/mid/high
    - allow internal links yes/no
    - create new note vs append section
    - optional prompt box
- hover preview:
  - on hover of a link, show the summary extracted from `internal/link-info.md`
  - if missing summary, UI can lazy-request one via the library (which updates `internal/link-info.md` deterministically)

### Key storage and privacy

The UI handles the user’s LLM API key.

Rules:

- The vault export must never contain API keys.
- Runtime caches that contain raw LLM outputs (JSON) are stored outside the vault:
  - browser: IndexedDB
  - desktop: app data directory
- The `internal/` folder inside the vault contains only `.md` protocol files, no JSON.

## Edge cases and stability constraints

### Large files and context limits

To handle large notes:

- Chunk input note by sections or by token/character budget.
- Ensure chunk boundaries align with line IDs:
  - chunk is a contiguous set of lines
  - LLM evidence always references stable `^L######` IDs
- Merge stage-one results deterministically in runtime internal state:
  - unify by canonical concept title (normalized)
  - union evidence lists
  - keep reasons concise and unique
  - resolve collisions in stage two

### Overlinking control

To avoid unreadable “blue soup”:

- Apply density limits at deterministic phase:
  - max links per line
  - max links per N lines
  - do not link the same target multiple times in the same paragraph region unless explicitly requested
- Prefer first-mention linking and then occasional reinforcement.

### Matching hazards

Substring matching can be ambiguous:

- “AI” inside “MAINTAIN” is a false positive
- Punctuation variants (“DCF,” vs “DCF”)
- Case variants

Deterministic matching protocol:

- The LLM provides `match_text` copied verbatim from the evidence span.
- The patcher matches exact substring occurrences only.
- Optional enhancements:
  - word-boundary enforcement for alphanumeric terms
  - allow punctuation trimming only if explicitly configured

### User edits after linking

Users will edit `linked/`. To stay safe:

- Patch engine relies on `^L######` for addressing, not absolute line indices.
- If the user deletes or alters that ID token, addressing will fail for that line; failures are logged.
- Generated blocks are bounded so the system can later replace/remove only those regions without affecting user text.

### Raw vs linked lifecycle

Raw is a stable reference. Linked is the living workspace.

Recommended policy:

- Never patch `raw/` after initial creation.
- If a “rebuild from scratch” is requested:
  - regenerate `raw/` and `assets/`
  - regenerate `linked/` fresh from `raw/`
  - preserve user edits only if an advanced three-way merge strategy is enabled (optional future work, high complexity)

---

End of spec.
```