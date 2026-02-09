# vault_compiler_phase_02_conversion.md

> Convert heterogeneous input formats to Markdown with stable line IDs, extracting assets as needed.

---

## 02.1 Purpose

This phase transforms every ingested file into a Markdown note with stable line IDs (`^L######`). It handles diverse formats, extracts embedded assets (images from DOCX, etc.), and ensures every semantic line has a permanent address that will never drift.

---

## 02.2 Scope (IN / OUT)

### IN
- Text/code/CSV/JSON/XML → Markdown conversion
- Office (docx/pptx/xlsx) → Markdown + asset extraction
- PDF → Markdown + asset extraction
- Image/audio/video → Asset + stub note
- Binary → Asset + stub note
- Line-ID (`^L######`) assignment
- Asset reference generation

### OUT
- Vault folder structure creation — Phase 03
- Frontmatter injection — Phase 03
- LLM analysis — Phase 05

---

## 02.3 Deliverables

- [ ] [D02-01] Create `/src/converters/base-converter.ts`
  - [ ] Abstract `IConverter` interface
  - [ ] `convert(buffer: FileBuffer): Promise<ConversionResult>`
- [ ] [D02-02] Create `/src/converters/text-converter.ts`
  - [ ] Handle .txt, .md, code files
  - [ ] Preserve structure, assign line IDs
- [ ] [D02-03] Create `/src/converters/structured-converter.ts`
  - [ ] Handle .csv, .json, .xml, .yaml
  - [ ] Convert to readable Markdown tables/blocks
- [ ] [D02-04] Create `/src/converters/office-converter.ts`
  - [ ] Handle .docx using mammoth.js
  - [ ] Handle .pptx (slide-by-slide)
  - [ ] Handle .xlsx (sheet-by-sheet)
  - [ ] Extract embedded images
- [ ] [D02-05] Create `/src/converters/pdf-converter.ts`
  - [ ] Extract text with pdf-parse
  - [ ] Page markers in output
  - [ ] Extract embedded images if feasible
- [ ] [D02-06] Create `/src/converters/media-converter.ts`
  - [ ] Handle images → stub note + asset
  - [ ] Handle audio/video → stub note + asset
  - [ ] Include metadata (filename, size)
- [ ] [D02-07] Create `/src/line-id/assigner.ts`
  - [ ] `assignLineIds(lines: string[]): AddressedLine[]`
  - [ ] Sequential ID generation (L000001, L000002, ...)
  - [ ] One semantic unit per line
- [ ] [D02-08] Create `/src/line-id/validator.ts`
  - [ ] `validateLineIds(content: string): ValidationResult`
  - [ ] Detect duplicates, gaps, malformed IDs
- [ ] [D02-09] Create `/src/converters/index.ts`
  - [ ] Factory function to select converter by FileType
  - [ ] `convertAll(buffers: FileBuffer[]): Promise<ConversionResult[]>`
- [ ] [D02-10] Write conversion tests

---

## 02.4 Implementation Details

### 02.4.1 ConversionResult Interface

```typescript
interface ConversionResult {
  internalName: string;       // SRC_00042
  obsidianTitle: string;      // Clean title for filename
  markdown: string;           // Full content with line IDs
  assets: ExtractedAsset[];   // Extracted images, etc.
  lineCount: number;
}

interface ExtractedAsset {
  assetId: string;            // IMG_0001, IMG_0002, etc.
  fileName: string;           // output filename
  buffer: Buffer;
  mimeType: string;
}
```

### 02.4.2 Line-ID Assignment Protocol

```typescript
// Input lines (after conversion):
const lines = [
  "# Introduction",
  "",
  "This is the first paragraph.",
  "This is the second paragraph."
];

// Output with IDs:
const addressed = [
  "# Introduction ^L000001",
  " ^L000002",              // Empty lines still get IDs
  "This is the first paragraph. ^L000003",
  "This is the second paragraph. ^L000004"
];
```

### 02.4.3 Asset Reference in Markdown

```markdown
![[assets/SRC_00042/img_0001.webp]] ^L000210
```

### 02.4.4 Stub Note for Media

```markdown
---
internal_name: SRC_00055
source_origin: "file://photos/sunset.jpg"
ingested_at: 2026-02-08
---

# sunset.jpg ^L000001

**Type:** Image ^L000002
**Size:** 2.4 MB ^L000003

![[assets/SRC_00055/sunset.jpg]] ^L000004
```

---

## 02.5 Isolation Requirements

- **Inputs required**: Phase 01 `FileBuffer[]`, `IngestionManifest`
- **Outputs produced**: `ConversionResult[]` with Markdown + assets for Phase 03
- **No forward dependencies**: Confirmed

---

## 02.6 Gap Checklist

- [ ] Are empty lines assigned IDs (to preserve line stability)?
- [ ] Are code blocks kept intact (no line breaks inserted)?
- [ ] Are lists and tables converted correctly from Office docs?
- [ ] Are asset filenames collision-free within a note?

---

## 02.7 Gate Checklist

- [ ] All FileType values have a corresponding converter
- [ ] Every output line ends with exactly one `^L######`
- [ ] Line IDs are sequential within each file
- [ ] Extracted assets are correctly referenced in Markdown
- [ ] No line exceeds reasonable length (wrap if needed before ID assignment)

---

## 02.8 Verification Tests

### Unit Tests
- [ ] `text-converter.test.ts`: Plain text conversion
- [ ] `text-converter.test.ts`: Markdown passthrough
- [ ] `structured-converter.test.ts`: CSV to table
- [ ] `structured-converter.test.ts`: JSON to code block
- [ ] `office-converter.test.ts`: DOCX with images
- [ ] `pdf-converter.test.ts`: Multi-page PDF
- [ ] `line-id.test.ts`: Sequential assignment
- [ ] `line-id.test.ts`: Validation catches duplicates

### Integration Tests
- [ ] `conversion.test.ts`: Mixed input types full pipeline

---

## 02.9 Test Results

| Test ID | Status | Notes |
|---------|--------|-------|
| Plain text | ⬜ Pending | |
| Markdown passthrough | ⬜ Pending | |
| CSV to table | ⬜ Pending | |
| DOCX with images | ⬜ Pending | |
| PDF multi-page | ⬜ Pending | |
| Line ID assignment | ⬜ Pending | |
| Mixed pipeline | ⬜ Pending | |

---

## 02.10 Completion Criteria

This phase is DONE when all of the following are true:

- [ ] All deliverables marked `[x]`
- [ ] All gap checklist items answered affirmatively
- [ ] All gate checklist items passing
- [ ] All verification tests passing
- [ ] Test results table updated with outcomes

> Proceed to Phase 03 only after all completion criteria are satisfied.
