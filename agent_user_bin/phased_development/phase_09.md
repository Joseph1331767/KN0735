# vault_compiler_phase_09_stage4.md

> Implement LLM Stage 4 — generate concept summaries for hover preview, stored in `internal/link-info.md`.

---

## 09.1 Purpose

This phase generates brief summaries for each concept/link target. These summaries are stored in a vault-resident file (`internal/link-info.md`) so the UI can display hover previews without making LLM calls on every hover.

---

## 09.2 Scope (IN / OUT)

### IN
- Stage 4 prompt construction per concept
- Summary generation per concept
- `internal/link-info.md` block protocol
- Atomic update (BEGIN/END markers)
- On-demand summary generation for missing entries

### OUT
- Hover preview data for UI (Phase 15)

---

## 09.3 Deliverables

- [ ] [D09-01] Create `/src/stages/stage4.ts`
  - [ ] `runStage4(concepts: string[], provider: ILLMProvider): Promise<Stage4Result>`
  - [ ] Batch concepts for efficiency
- [ ] [D09-02] Create `/src/stages/stage4-prompt.ts`
  - [ ] Build summary request prompt
  - [ ] Include context from notes mentioning concept
- [ ] [D09-03] Create `/src/internal/link-info.ts`
  - [ ] `readLinkInfo(vaultPath: string): LinkInfoMap`
  - [ ] `writeLinkInfo(vaultPath: string, info: LinkInfoMap): void`
  - [ ] Parse/generate block-formatted entries
- [ ] [D09-04] Create `/src/internal/link-info-updater.ts`
  - [ ] Atomic update protocol (find BEGIN/END, replace interior)
  - [ ] Add new entries without losing existing
- [ ] [D09-05] Write Stage 4 tests

---

## 09.4 Implementation Details

### 09.4.1 Link-Info Block Format

```markdown
<!--BEGIN:CONCEPT:Discounted Cash Flow-->
## Discounted Cash Flow
one_liner:: Valuation method estimating today's value of future cash flows.
aliases:: DCF
related:: [[Net Present Value]], [[WACC]]
sources:: SRC_00042@L000120
<!--END:CONCEPT:Discounted Cash Flow-->
```

### 09.4.2 LinkInfoEntry Interface

```typescript
interface LinkInfoEntry {
  title: string;
  one_liner: string;
  aliases: string[];
  related: string[];
  sources: string[];          // internal_name@line_id
}
```

### 09.4.3 Atomic Update Protocol

```typescript
function updateLinkInfoEntry(
  content: string,
  entry: LinkInfoEntry
): string {
  const beginMarker = `<!--BEGIN:CONCEPT:${entry.title}-->`;
  const endMarker = `<!--END:CONCEPT:${entry.title}-->`;
  
  // If markers exist: replace interior
  // If not: append new block at end
}
```

---

## 09.5 Isolation Requirements

- **Inputs required**: Concept list from Stage 2, note content for context
- **Outputs produced**: `internal/link-info.md` with summaries
- **No forward dependencies**: Confirmed

---

## 09.6 Gap Checklist

- [ ] Are existing entries preserved when adding new ones?
- [ ] Are duplicate concepts handled (update vs create)?
- [ ] Is the file valid Markdown after updates?

---

## 09.7 Gate Checklist

- [ ] Stage 4 generates summaries for all concepts
- [ ] `internal/link-info.md` is valid Markdown
- [ ] Atomic updates preserve existing entries
- [ ] Entries can be parsed back correctly

---

## 09.8 Verification Tests

### Unit Tests
- [ ] `link-info.test.ts`: Parse existing entries
- [ ] `link-info.test.ts`: Generate new entry
- [ ] `link-info-updater.test.ts`: Atomic update

### Integration Tests
- [ ] `stage4.test.ts`: Full summary generation

---

## 09.9 Test Results

| Test ID | Status | Notes |
|---------|--------|-------|
| Parse entries | ⬜ Pending | |
| Generate entry | ⬜ Pending | |
| Atomic update | ⬜ Pending | |
| Full Stage 4 | ⬜ Pending | |

---

## 09.10 Completion Criteria

- [ ] All deliverables marked `[x]`
- [ ] All gap/gate items passing
- [ ] All tests passing

> Proceed to Phase 10 only after all completion criteria are satisfied.
