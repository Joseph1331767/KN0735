# vault_compiler_phase_16_ui_menus.md

> Build context menu actions and the generation settings panel.

---

## 16.1 Purpose

This phase adds interactive context menus for text selection (Make Link, Make Future Link) and the generation settings panel for dead-end links (length, allow-links, mode, optional prompt).

---

## 16.2 Scope (IN / OUT)

### IN
- Right-click context menu on selected text
- "Make link" action
- "Make future link" action
- Dead-link click handler
- "Generate" panel (length, allow-links, mode, prompt box)

### OUT
- Complete UI functionality

---

## 16.3 Deliverables

- [ ] [D16-01] Create `/src/ui/context-menu/ContextMenu.tsx`
  - [ ] Position at cursor
  - [ ] Menu items based on selection/link state
- [ ] [D16-02] Create `/src/ui/context-menu/menu-items.ts`
  - [ ] "Make Link" action
  - [ ] "Make Future Link" action
  - [ ] "Generate" action (for dead links)
- [ ] [D16-03] Create `/src/ui/generate/GeneratePanel.tsx`
  - [ ] Length selector (low/mid/high)
  - [ ] Allow links toggle
  - [ ] Mode selector (new note / append)
  - [ ] Optional prompt text area
- [ ] [D16-04] Create `/src/ui/generate/generate-service.ts`
  - [ ] Connect to VaultCompiler.generateContent
  - [ ] Handle generation results
- [ ] [D16-05] Create `/src/ui/disambiguation/DisambiguationDialog.tsx`
  - [ ] Show multiple match options
  - [ ] User selects correct target
- [ ] [D16-06] Wire all UI actions to library
- [ ] [D16-07] Write context menu tests

---

## 16.4 Implementation Details

### 16.4.1 Context Menu Items

```
On selected text:
├── Make Link → deterministic matching
├── Make Future Link → create [[selection]]
└── Copy

On dead link (right-click or click):
├── Generate → open Generate panel
└── Create Empty Note
```

### 16.4.2 Generate Panel

```
┌─────────────────────────────────────┐
│ Generate: Net Present Value         │
├─────────────────────────────────────┤
│ Length:  ○ Low  ● Mid  ○ High       │
│ Allow Links: [✓]                    │
│ Mode:  ● New Note  ○ Append Section │
│ ─────────────────────────────────── │
│ Optional prompt:                    │
│ ┌─────────────────────────────────┐ │
│ │ Focus on investment context... │ │
│ └─────────────────────────────────┘ │
│                                     │
│          [ Cancel ] [ Generate ]    │
└─────────────────────────────────────┘
```

---

## 16.5 Gate Checklist

- [ ] Context menu appears on right-click
- [ ] Make Link works for matched titles
- [ ] Generate panel opens for dead links
- [ ] Generated content appears in vault

---

## 16.6 Test Results

| Test ID | Status | Notes |
|---------|--------|-------|
| Context menu | ⬜ Pending | |
| Make link | ⬜ Pending | |
| Generate | ⬜ Pending | |

---

## 16.7 Completion Criteria

- [ ] All deliverables and tests complete

> Proceed to Phase 17 only after all completion criteria are satisfied.
