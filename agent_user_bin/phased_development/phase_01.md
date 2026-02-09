# vault_compiler_phase_01_ingestion.md

> Build the file ingestion pipeline that accepts single files, multiple files, folders, and zipped archives.

---

## 01.1 Purpose

This phase creates the entry point for all content that flows into the vault compiler. It handles file type detection, zip extraction, folder traversal, and produces an ingestion manifest that tracks the origin of every piece of content.

---

## 01.2 Scope (IN / OUT)

### IN
- Single file ingestion
- Multiple file ingestion
- Folder ingestion (recursive)
- Zip archive extraction (nested folder support)
- File type detection (MIME + extension)
- Ingestion manifest generation
- Source origin tracking

### OUT
- Format conversion — Phase 02
- Markdown generation — Phase 02
- Asset extraction — Phase 02

---

## 01.3 Deliverables

- [ ] [D01-01] Create `/src/ingestion/file-reader.ts`
  - [ ] `readFile(path: string): Promise<FileBuffer>`
  - [ ] `readFiles(paths: string[]): Promise<FileBuffer[]>`
  - [ ] `readFolder(path: string): Promise<FileBuffer[]>` (recursive)
- [ ] [D01-02] Create `/src/ingestion/type-detector.ts`
  - [ ] Detect by extension (primary)
  - [ ] Detect by MIME/magic bytes (fallback)
  - [ ] Return `FileType` enum
- [ ] [D01-03] Create `/src/ingestion/zip-extractor.ts`
  - [ ] Extract zip to temp directory
  - [ ] Handle nested folders within zip
  - [ ] Preserve folder structure
- [ ] [D01-04] Create `/src/ingestion/manifest.ts`
  - [ ] `IngestionManifest` interface
  - [ ] `ManifestEntry` with source origin
  - [ ] `createManifest(files: FileBuffer[]): IngestionManifest`
- [ ] [D01-05] Create `/src/ingestion/index.ts`
  - [ ] `ingest(input: string | string[]): Promise<IngestionResult>`
  - [ ] Unified entry point for all input types
- [ ] [D01-06] Write ingestion tests
  - [ ] Test single file
  - [ ] Test multiple files
  - [ ] Test folder
  - [ ] Test zip file

---

## 01.4 Implementation Details

### 01.4.1 FileBuffer Interface

```typescript
interface FileBuffer {
  originalPath: string;       // Original input path
  relativePath: string;       // Path within zip or folder
  fileName: string;           // Base name
  extension: string;          // Lowercase, no dot
  fileType: FileType;         // Detected type
  buffer: Buffer;             // Raw content
  sourceOrigin: string;       // Provenance string
}
```

### 01.4.2 FileType Enum

```typescript
enum FileType {
  TEXT = 'text',
  MARKDOWN = 'markdown',
  CODE = 'code',
  CSV = 'csv',
  JSON = 'json',
  XML = 'xml',
  DOCX = 'docx',
  PPTX = 'pptx',
  XLSX = 'xlsx',
  PDF = 'pdf',
  IMAGE = 'image',
  AUDIO = 'audio',
  VIDEO = 'video',
  BINARY = 'binary'
}
```

### 01.4.3 Source Origin Format

```typescript
// Examples:
// "file://C:/docs/notes.txt"
// "zip://archive.zip/path/to/file.docx"
// "folder://project/src/main.ts"
```

### 01.4.4 Ingestion Manifest

```typescript
interface IngestionManifest {
  buildId: string;            // Timestamp-based ID
  ingestedAt: string;         // ISO date
  totalFiles: number;
  entries: ManifestEntry[];
}

interface ManifestEntry {
  internalName: string;       // SRC_00001, SRC_00002, etc.
  fileName: string;
  fileType: FileType;
  sourceOrigin: string;
  sizeBytes: number;
}
```

---

## 01.5 Isolation Requirements

- **Inputs required**: Phase 00 types (`FileType`, `VaultCompilerError`)
- **Outputs produced**: `IngestionManifest`, `FileBuffer[]` for Phase 02
- **No forward dependencies**: Confirmed

---

## 01.6 Gap Checklist

- [ ] Can the system handle files with no extension?
- [ ] Can the system handle deeply nested zips?
- [ ] Does source origin preserve full path for provenance?
- [ ] Are symbolic links handled safely (or rejected)?

---

## 01.7 Gate Checklist

- [ ] `ingest()` accepts single file path
- [ ] `ingest()` accepts array of file paths
- [ ] `ingest()` accepts folder path
- [ ] `ingest()` extracts and processes zip files
- [ ] All file types are correctly detected
- [ ] Manifest is generated with correct counts

---

## 01.8 Verification Tests

### Unit Tests
- [ ] `file-reader.test.ts`: Read single file
- [ ] `file-reader.test.ts`: Read multiple files
- [ ] `file-reader.test.ts`: Read folder recursively
- [ ] `type-detector.test.ts`: Detect all FileType values
- [ ] `zip-extractor.test.ts`: Extract simple zip
- [ ] `zip-extractor.test.ts`: Extract nested zip

### Integration Tests
- [ ] `ingestion.test.ts`: Full pipeline with mixed inputs

---

## 01.9 Test Results

| Test ID | Status | Notes |
|---------|--------|-------|
| Read single file | ⬜ Pending | |
| Read multiple files | ⬜ Pending | |
| Read folder | ⬜ Pending | |
| Detect file types | ⬜ Pending | |
| Extract zip | ⬜ Pending | |
| Full pipeline | ⬜ Pending | |

---

## 01.10 Completion Criteria

This phase is DONE when all of the following are true:

- [ ] All deliverables marked `[x]`
- [ ] All gap checklist items answered affirmatively
- [ ] All gate checklist items passing
- [ ] All verification tests passing
- [ ] Test results table updated with outcomes

> Proceed to Phase 02 only after all completion criteria are satisfied.
