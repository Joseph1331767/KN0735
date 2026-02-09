# vault_compiler_phase_15_ui_browser.md

> Build the vault browser view and hover preview functionality.

---

## 15.1 Purpose

This phase creates the vault browsing interface. Users can navigate `linked/` notes in a tree view, read note content, and see hover previews when mousing over links.

---

## 15.2 Scope (IN / OUT)

### IN
- `linked/` folder tree view
- Note content viewer (Markdown rendered)
- Link hover detection
- Hover preview panel (summary from `internal/link-info.md`)
- Lazy summary request for missing entries

### OUT
- Context menus — Phase 16

---

## 15.3 Deliverables

- [ ] [D15-01] Create `/src/ui/browser/FileTree.tsx`
  - [ ] Tree view of `linked/` folder
  - [ ] Expand/collapse folders
  - [ ] File icons by type
- [ ] [D15-02] Create `/src/ui/browser/NoteViewer.tsx`
  - [ ] Render Markdown content
  - [ ] Syntax highlighting for code
  - [ ] Link styling (existing vs future)
- [ ] [D15-03] Create `/src/ui/hover/HoverPreview.tsx`
  - [ ] Position near cursor
  - [ ] Show summary from link-info.md
  - [ ] Loading state for lazy requests
- [ ] [D15-04] Create `/src/ui/hover/hover-service.ts`
  - [ ] Detect link hover events
  - [ ] Fetch summary from internal/link-info.md
  - [ ] Request generation if missing
- [ ] [D15-05] Style browser components
  - [ ] Sidebar + main content layout
  - [ ] Link color coding (live vs dead)
- [ ] [D15-06] Write browser tests

---

## 15.4 Implementation Details

### 15.4.1 Link Styling

```css
/* Live link - note exists */
.link-live { color: var(--link-color); }

/* Dead link - future link, no note */
.link-dead { color: var(--muted-color); font-style: italic; }
```

### 15.4.2 Hover Preview Content

```
┌──────────────────────────────────┐
│ Discounted Cash Flow             │
│ ─────────────────────────────    │
│ Valuation method estimating      │
│ today's value of future cash     │
│ flows.                           │
│                                  │
│ Related: NPV, WACC               │
└──────────────────────────────────┘
```

---

## 15.5 Isolation Requirements

- **Inputs required**: Vault folder structure, `internal/link-info.md`
- **Outputs produced**: Interactive vault browser UI
- **No forward dependencies**: Confirmed

---

## 15.6 Gate Checklist

- [ ] File tree displays correctly
- [ ] Notes render as Markdown
- [ ] Hover preview shows on link hover
- [ ] Dead links styled differently

---

## 15.7 Verification Tests

- [ ] Tree navigation
- [ ] Note rendering
- [ ] Hover preview display
- [ ] Missing summary lazy load

---

## 15.8 Test Results

| Test ID | Status | Notes |
|---------|--------|-------|
| Tree nav | ⬜ Pending | |
| Rendering | ⬜ Pending | |
| Hover | ⬜ Pending | |
| Lazy load | ⬜ Pending | |

---

## 15.9 Completion Criteria

- [ ] All deliverables and tests complete

> Proceed to Phase 16 only after all completion criteria are satisfied.
