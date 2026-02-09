# vault_compiler_phase_03_vault_builder.md

> Assemble the vault folder structure from converted content with proper naming, frontmatter, and asset organization.

---

## 03.1 Purpose

This phase takes the converted Markdown notes and assets and builds the actual Obsidian vault folder structure. It creates the four core directories (`raw/`, `assets/`, `linked/`, `internal/`), applies filename sanitization, injects frontmatter, and organizes assets by source note.

---

## 03.2 Scope (IN / OUT)

### IN
- Vault root folder creation
- `raw/`, `assets/`, `linked/`, `internal/` directory creation
- Filename sanitization (forbidden chars, reserved names)
- Frontmatter injection (`internal_name`, `source_origin`, `ingested_at`)
- Asset organization under `assets/<internal_name>/`
- `linked/` as initial copy of `raw/`

### OUT
- LLM prompting — Phase 04
- Link insertion — Phase 07
- Content generation — Phases 05-11

---

## 03.3 Deliverables

- [ ] [D03-01] Create `/src/vault-builder/sanitizer.ts`
  - [ ] Replace forbidden chars: `/ \ : * ? " < > |` → `-`
  - [ ] Collapse repeated dashes/whitespace
  - [ ] Trim leading/trailing spaces and dots
  - [ ] Enforce max length (120 chars)
  - [ ] Handle Windows reserved names (CON, PRN, etc.)
- [ ] [D03-02] Create `/src/vault-builder/frontmatter.ts`
  - [ ] `injectFrontmatter(content: string, meta: NoteMeta): string`
  - [ ] YAML format with `internal_name`, `source_origin`, `ingested_at`
- [ ] [D03-03] Create `/src/vault-builder/structure.ts`
  - [ ] `createVaultStructure(config: VaultConfig): Promise<void>`
  - [ ] Create all four directories
- [ ] [D03-04] Create `/src/vault-builder/writer.ts`
  - [ ] `writeRawNotes(results: ConversionResult[]): Promise<void>`
  - [ ] `writeAssets(results: ConversionResult[]): Promise<void>`
  - [ ] `copyToLinked(): Promise<void>` (copy raw/ to linked/)
- [ ] [D03-05] Create `/src/vault-builder/internal-files.ts`
  - [ ] Create empty `internal/link-info.md`
  - [ ] Create empty `internal/future-links.md`
  - [ ] Create `internal/audit-log.md` with header
- [ ] [D03-06] Create `/src/vault-builder/index.ts`
  - [ ] `buildVault(results: ConversionResult[], config: VaultConfig): Promise<VaultResult>`
  - [ ] Orchestrate all vault building steps
- [ ] [D03-07] Write vault builder tests

---

## 03.4 Implementation Details

### 03.4.1 Vault Folder Layout

```
<VaultRoot>/
├── raw/
│   ├── Clean_Title_One.md
│   └── Clean_Title_Two.md
├── assets/
│   ├── SRC_00042/
│   │   ├── img_0001.webp
│   │   └── img_0002.webp
│   └── SRC_00055/
│       └── sunset.jpg
├── linked/
│   ├── Clean_Title_One.md    (copy of raw/)
│   └── Clean_Title_Two.md
└── internal/
    ├── link-info.md
    ├── future-links.md
    └── audit-log.md
```

### 03.4.2 Frontmatter Format

```yaml
---
internal_name: SRC_00042
source_origin: "zip://archive.zip/path/to/original.docx"
ingested_at: 2026-02-08
---
```

### 03.4.3 Filename Sanitization Examples

| Input | Output |
|-------|--------|
| `Report: Q1 2026.docx` | `Report-Q1-2026.md` |
| `CON.txt` | `CON-note.md` |
| `file///name.md` | `file-name.md` |
| `  spaces  .md` | `spaces.md` |

### 03.4.4 Initial Audit Log

```markdown
# Vault Compiler Audit Log

## 2026-02-08T14:32:11-05:00 build
- Build ID: build_20260208_143211
- Status: Vault structure created
- Files in raw/: 42
- Assets extracted: 109
```

---

## 03.5 Isolation Requirements

- **Inputs required**: Phase 02 `ConversionResult[]`, Phase 00 `VaultConfig`
- **Outputs produced**: Complete vault folder structure ready for LLM processing
- **No forward dependencies**: Confirmed

---

## 03.6 Gap Checklist

- [ ] Are all forbidden filename characters handled?
- [ ] Are Windows reserved names handled on all platforms?
- [ ] Does `linked/` exactly mirror `raw/` after copy?
- [ ] Are internal files valid Markdown?

---

## 03.7 Gate Checklist

- [ ] All four directories exist after build
- [ ] All notes have frontmatter with valid YAML
- [ ] All assets are organized under `assets/<internal_name>/`
- [ ] `linked/` contains exact copies of `raw/` notes
- [ ] Internal files are created with correct structure

---

## 03.8 Verification Tests

### Unit Tests
- [ ] `sanitizer.test.ts`: Forbidden character replacement
- [ ] `sanitizer.test.ts`: Reserved name handling
- [ ] `sanitizer.test.ts`: Max length truncation
- [ ] `frontmatter.test.ts`: YAML injection
- [ ] `frontmatter.test.ts`: Existing frontmatter preservation

### Integration Tests
- [ ] `vault-builder.test.ts`: Full vault creation
- [ ] `vault-builder.test.ts`: Verify linked/ mirrors raw/

---

## 03.9 Test Results

| Test ID | Status | Notes |
|---------|--------|-------|
| Forbidden chars | ⬜ Pending | |
| Reserved names | ⬜ Pending | |
| Max length | ⬜ Pending | |
| YAML injection | ⬜ Pending | |
| Full vault creation | ⬜ Pending | |
| Linked mirrors raw | ⬜ Pending | |

---

## 03.10 Completion Criteria

This phase is DONE when all of the following are true:

- [ ] All deliverables marked `[x]`
- [ ] All gap checklist items answered affirmatively
- [ ] All gate checklist items passing
- [ ] All verification tests passing
- [ ] Test results table updated with outcomes

> Proceed to Phase 04 only after all completion criteria are satisfied.
