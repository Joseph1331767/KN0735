# vault_compiler_phase_14_ui_upload.md

> Build the UI layer for file ingestion and pipeline progress visualization.

---

## 14.1 Purpose

This phase creates the frontend UI for uploading files and monitoring pipeline progress. Users can drag-drop files, select folders/zips, and watch real-time progress as their vault is compiled.

---

## 14.2 Scope (IN / OUT)

### IN
- File upload (drag-drop, file picker)
- Folder upload
- Zip file handling
- Progress reporting (per file, per stage, per patch)
- Error display

### OUT
- Vault browsing — Phase 15
- Context menus — Phase 16

---

## 14.3 Deliverables

- [ ] [D14-01] Create `/src/ui/App.tsx` (or `.ts` + HTML)
  - [ ] Main application shell
  - [ ] Route between upload and browser views
- [ ] [D14-02] Create `/src/ui/upload/DropZone.tsx`
  - [ ] Drag-drop file area
  - [ ] File type icons
  - [ ] Multiple file selection
- [ ] [D14-03] Create `/src/ui/upload/FileList.tsx`
  - [ ] Display queued files
  - [ ] Remove file option
- [ ] [D14-04] Create `/src/ui/progress/ProgressPanel.tsx`
  - [ ] Overall progress bar
  - [ ] Per-stage status indicators
  - [ ] Current file indicator
- [ ] [D14-05] Create `/src/ui/progress/ErrorPanel.tsx`
  - [ ] Display errors with details
  - [ ] Retry option if applicable
- [ ] [D14-06] Create `/src/ui/api/compiler-bridge.ts`
  - [ ] Connect UI to VaultCompiler library
  - [ ] Progress event handling
- [ ] [D14-07] Style with CSS
  - [ ] Modern, premium design
  - [ ] Dark mode support
- [ ] [D14-08] Write UI tests

---

## 14.4 Implementation Details

### 14.4.1 Progress Events

```typescript
interface ProgressEvent {
  stage: 'ingestion' | 'conversion' | 'analysis' | 'linking' | 'patching';
  current: number;
  total: number;
  currentFile?: string;
  message?: string;
}
```

### 14.4.2 UI Flow

```
1. User lands on Upload view
2. Drag-drop or select files
3. Click "Compile Vault"
4. Progress panel shows real-time status
5. On complete, redirect to Browser view
```

---

## 14.5 Isolation Requirements

- **Inputs required**: Phase 13 `VaultCompiler` library
- **Outputs produced**: File upload and progress UI
- **No forward dependencies**: Confirmed

---

## 14.6 Gate Checklist

- [ ] Files can be uploaded via drag-drop
- [ ] Files can be uploaded via picker
- [ ] Progress updates in real-time
- [ ] Errors display clearly

---

## 14.7 Verification Tests

- [ ] Upload single file
- [ ] Upload folder
- [ ] Upload zip
- [ ] Progress updates
- [ ] Error display

---

## 14.8 Test Results

| Test ID | Status | Notes |
|---------|--------|-------|
| Single file | ⬜ Pending | |
| Folder | ⬜ Pending | |
| Zip | ⬜ Pending | |
| Progress | ⬜ Pending | |
| Error | ⬜ Pending | |

---

## 14.9 Completion Criteria

- [ ] All deliverables and tests complete

> Proceed to Phase 15 only after all completion criteria are satisfied.
