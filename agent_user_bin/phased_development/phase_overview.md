# LLM-Powered Obsidian Vault Compiler — Development Phase Checklist (Abstracts + Purposes)

> **20 Phases** (00-19) | **TypeScript + Vite** | **Node.js backend :3221** | **Frontend :3222** | **npm package**

> This is the **high-level phase map** only (no deep task lists yet).  
> Next step: individual `.md` per phase with full tasks, gates, and verification.

---

## Phase 00 — Foundation + Core Types & Interfaces
**Purpose:** Establish the project structure, core TypeScript types, and abstract interfaces that all subsequent phases depend on.
- Define vault structure types (`VaultConfig`, `NoteMetadata`, `AssetRef`)
- Define line-ID system types (`LineId`, `AddressedLine`)
- Create abstract LLM provider interface
- Create abstract storage interface
- Establish error types and logging contracts

**Key outputs:**
- `/src/types/` — Core type definitions
- `/src/interfaces/` — Abstract interfaces for LLM/storage providers
- Project scaffolding with build/test configuration

---

## Phase 01 — File Ingestion + Archive Extraction
**Purpose:** Build the file ingestion pipeline that accepts single files, multiple files, folders, and zipped archives.
- Implement file reader with type detection
- Implement zip extraction with nested folder support
- Create ingestion manifest tracking source origins
- Build input normalization layer

**Key outputs:**
- `/src/ingestion/` — File reader, zip extractor, manifest builder
- Ingestion tests covering all input types

---

## Phase 02 — Format Conversion + Line-ID Assignment
**Purpose:** Convert heterogeneous input formats to Markdown with stable line IDs, extracting assets as needed.
- Text/code/CSV/JSON/XML → Markdown converters
- Office (docx/pptx/xlsx) → Markdown + asset extraction
- PDF → Markdown + asset extraction
- Image/audio/video → Asset + stub note
- Line-ID (`^L######`) assignment protocol

**Key outputs:**
- `/src/converters/` — Format-specific converter modules
- `/src/line-id/` — Line-ID assignment and validation
- `raw/` and `assets/` folder generation logic

---

## Phase 03 — Vault Builder + Structure Generation
**Purpose:** Assemble the vault folder structure from converted content with proper naming, frontmatter, and asset organization.
- Vault root naming (filesystem-safe)
- `raw/`, `assets/`, `linked/`, `internal/` directory creation
- Frontmatter injection (`internal_name`, `source_origin`, `ingested_at`)
- Asset organization under `assets/<internal_name>/`
- File naming sanitization protocol

**Key outputs:**
- `/src/vault-builder/` — Directory creation, frontmatter, naming
- Complete vault scaffold ready for LLM processing

---

## Phase 04 — LLM Provider Interface + Prompt Assembly
**Purpose:** Implement the LLM provider abstraction and prompt assembly system for the 6-stage orchestration.
- LLM provider interface implementation (accepts user-supplied endpoint/key)
- System prompt base policy
- Conditional injection system (code-heavy, legal, etc.)
- Prompt template engine
- Token budgeting and chunking strategy

**Key outputs:**
- `/src/llm/provider.ts` — Provider interface
- `/src/llm/prompts/` — System prompt, stage templates, injections
- `/src/llm/chunking.ts` — Token budget and chunk alignment

---

## Phase 05 — Stage 1: Per-File Analysis + Concept Harvesting
**Purpose:** Implement LLM Stage 1 — analyze each raw note and extract concept candidates with evidence.
- Stage 1 prompt construction
- Per-file analysis execution
- JSON output parsing and validation
- Concept candidate extraction with line-ID evidence
- Runtime internal state storage

**Key outputs:**
- `/src/stages/stage1.ts` — Analysis orchestration
- Runtime storage for `internal_name`, `obsidian_title`, `compressed_notes`, `concept_candidates`

---

## Phase 06 — Stage 2: Global Linking Plan
**Purpose:** Implement LLM Stage 2 — aggregate concept candidates and produce a global link insertion plan.
- Stage 2 prompt construction with all Stage 1 results
- Canonical title resolution
- Alias/surface form mapping
- Link insertion plan generation
- Future links identification

**Key outputs:**
- `/src/stages/stage2.ts` — Global linking orchestration
- Link plan data structure: `(internal_name, line_id, match_text, occurrence_index, target_title, display_text)`
- Future links registry population

---

## Phase 07 — Deterministic Patch Engine
**Purpose:** Build the core deterministic patching system that applies LLM plans mechanically with strict safety constraints.
- Line-ID addressing (`^L######` lookup)
- Substring matching with occurrence index
- Forbidden span detection (existing links, code spans, fenced blocks)
- Wikilink insertion (`[[target]]` / `[[target|display]]`)
- Non-destructive editing rules enforcement
- `linked/` creation from `raw/` copy

**Key outputs:**
- `/src/patcher/` — Core patch engine
- `/src/patcher/forbidden-spans.ts` — Span detection
- `/src/patcher/inserter.ts` — Link insertion logic

---

## Phase 08 — Stage 3: Second-Pass Refinement
**Purpose:** Implement LLM Stage 3 — review patched notes and propose corrections, additions, or removals.
- Stage 3 prompt with linked notes and prior outputs
- Additional insertion proposals
- Removal proposals (clearly incorrect links)
- Conflict detection (duplicates, alias collisions)
- Apply refinements via patch engine

**Key outputs:**
- `/src/stages/stage3.ts` — Refinement orchestration
- Conflict report data structure

---

## Phase 09 — Stage 4: Hover Summaries + Link-Info
**Purpose:** Implement LLM Stage 4 — generate concept summaries for hover preview, stored in `internal/link-info.md`.
- Stage 4 prompt construction
- Summary generation per concept
- `internal/link-info.md` block protocol
- Atomic update (BEGIN/END markers)
- On-demand summary generation for missing entries

**Key outputs:**
- `/src/stages/stage4.ts` — Summary generation
- `internal/link-info.md` — Vault-resident hover data

---

## Phase 10 — Stage 5: Dead-End Link Generation
**Purpose:** Implement LLM Stage 5 — generate content for "future links" (dead-end links) on user request.
- Generation prompt construction with context
- Length settings (low/mid/high)
- Allow-links toggle
- Output modes: new note vs. append section
- Optional user prompt integration
- Bounded generated blocks (BEGIN/END markers)

**Key outputs:**
- `/src/stages/stage5.ts` — Generation workflow
- New note creation or section append logic

---

## Phase 11 — Stage 6: Make Link Workflow
**Purpose:** Implement the deterministic "Make link" workflow triggered by user selection.
- Selection extraction and normalization
- Title matching (case-insensitive)
- Alias matching via `internal/link-info.md`
- Disambiguation handling (multiple matches)
- Future link creation and registry update
- `internal/future-links.md` deterministic append

**Key outputs:**
- `/src/stages/stage6.ts` — Make link orchestration
- `internal/future-links.md` — Future links registry

---

## Phase 12 — Audit Log + Error Handling
**Purpose:** Implement the audit trail and comprehensive error handling for all pipeline stages.
- `internal/audit-log.md` structure
- Build ID, counts, insertion errors, generation actions
- Error classification and logging
- Conflict accumulation across stages
- Debug export mode (optional)

**Key outputs:**
- `/src/audit/` — Audit log writer
- Error handling utilities

---

## Phase 13 — Headless Library Packaging
**Purpose:** Package the core pipeline as a headless, UI-agnostic library usable in browser, desktop, and server environments.
- Library entry points
- Settings interface (conversion options, linking density, generation limits)
- LLM provider injection
- Storage interface injection (IndexedDB, filesystem, memory)
- Vault output contract

**Key outputs:**
- `/src/lib/` — Public API surface
- Platform-agnostic build configuration

---

## Phase 14 — UI: File Upload + Progress Reporting
**Purpose:** Build the UI layer for file ingestion and pipeline progress visualization.
- File upload (drag-drop, file picker)
- Folder upload
- Zip handling
- Progress reporting (per file, per stage, per patch pass)
- Error display

**Key outputs:**
- `/src/ui/upload/` — Upload components
- `/src/ui/progress/` — Progress indicators

---

## Phase 15 — UI: Vault Browser + Hover Preview
**Purpose:** Build the vault browser view and hover preview functionality.
- `linked/` folder tree view
- Note content viewer
- Link hover detection
- Hover preview panel (summary from `internal/link-info.md`)
- Lazy summary request for missing entries

**Key outputs:**
- `/src/ui/browser/` — Vault browser components
- `/src/ui/hover/` — Hover preview system

---

## Phase 16 — UI: Context Menus + Generate Panel
**Purpose:** Build context menu actions and the generation settings panel.
- Right-click context menu on selected text
- "Make link" action
- "Make future link" action
- Dead-link click handler
- "Generate" panel (length, allow-links, mode, prompt box)

**Key outputs:**
- `/src/ui/context-menu/` — Context menu components
- `/src/ui/generate/` — Generation settings panel

---

## Phase 17 — Edge Cases + Stability Hardening
**Purpose:** Address edge cases, overlinking control, and stability constraints.
- Large file chunking with line-ID alignment
- Overlinking density limits
- Substring matching hazards (word boundaries, punctuation)
- User edit resilience (line-ID drift handling)
- Raw vs. linked lifecycle enforcement

**Key outputs:**
- Hardened patcher with edge case handling
- Overlinking limiter configuration
- Stability test suite

---

## Phase 18 — Integration Testing + End-to-End Validation
**Purpose:** Comprehensive integration testing across the full pipeline.
- End-to-end ingestion → vault export tests
- Multi-format input test suite
- LLM mock/stub for deterministic testing
- Patch engine correctness validation
- UI workflow tests

**Key outputs:**
- `/src/tests/integration/` — Integration test suite
- Test fixtures and expected outputs

---

## Phase 19 — CLI + npm Packaging + Deployment
**Purpose:** Package the complete system as an npm-installable CLI tool with quick setup and secure vault targeting.
- CLI entry point (`vault-compiler` command)
- `init` command: creates `.vault-compiler.json` in vault folder
- `serve` command: starts backend (3221) + frontend (3222)
- `build` command: runs full pipeline without server
- npm package configuration (`package.json`, bin scripts)
- Path traversal security enforcement
- API key storage in user home directory (`~/.vault-compiler/keys.json`)
- README with quick start guide

**Key outputs:**
- `/bin/cli.ts` — CLI entry point
- `package.json` — npm package manifest
- `README.md` — Quick start documentation
- Security middleware for vault folder restriction

---

## System Completeness Checklist

After all 20 phases (00-19), the system provides:

- [x] **Ingest** any files (single, multiple, folders, zips)
- [x] **Convert** to Markdown with stable line IDs
- [x] **Build** vault structure (raw/, assets/, linked/, internal/)
- [x] **Analyze** with LLM (6-stage orchestration)
- [x] **Patch** deterministically (safe, non-destructive)
- [x] **Generate** missing notes on demand
- [x] **Link** via right-click Make Link workflow
- [x] **Preview** hover summaries
- [x] **Audit** all actions in Markdown log
- [x] **Serve** via Node.js backend + Vite frontend
- [x] **Install** via `npm install -g vault-compiler`
- [x] **Secure** vault folder restriction + no keys in vault

---

## Next Step
Use `/phase` to synchronize and begin executing Phase 00.

