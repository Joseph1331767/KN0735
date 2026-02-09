# vault_compiler_phase_11_stage6.md

> Implement the deterministic "Make link" workflow triggered by user selection.

---

## 11.1 Purpose

When a user right-clicks text and chooses "Make link", this workflow determines how to link it. Most cases are deterministic (no LLM needed): match against existing titles or aliases. Only disambiguation requires optional LLM assistance.

---

## 11.2 Scope (IN / OUT)

### IN
- Selection extraction and normalization
- Title matching (case-insensitive)
- Alias matching via `internal/link-info.md`
- Disambiguation handling (multiple matches)
- Future link creation
- `internal/future-links.md` deterministic append

### OUT
- Linked text in `linked/` notes
- Future links registry updates

---

## 11.3 Deliverables

- [ ] [D11-01] Create `/src/stages/stage6.ts`
  - [ ] `makeLink(selection: TextSelection): LinkResult`
  - [ ] Deterministic matching first
- [ ] [D11-02] Create `/src/stages/stage6-matcher.ts`
  - [ ] `matchTitle(selection: string, titles: string[]): MatchResult`
  - [ ] Case-insensitive exact match
  - [ ] Alias lookup from link-info
- [ ] [D11-03] Create `/src/internal/future-links.ts`
  - [ ] `readFutureLinks(vaultPath: string): FutureLink[]`
  - [ ] `addFutureLink(vaultPath: string, link: FutureLink): void`
  - [ ] Fenced block format (tab-separated)
- [ ] [D11-04] Create `/src/types/make-link.ts`
  - [ ] `TextSelection` interface
  - [ ] `LinkResult` interface
  - [ ] `MatchResult` enum (exact, alias, multiple, none)
- [ ] [D11-05] Write Stage 6 tests

---

## 11.4 Implementation Details

### 11.4.1 Make Link Algorithm

```typescript
function makeLink(selection: TextSelection): LinkResult {
  // 1. Normalize selection (trim, collapse whitespace)
  // 2. Check exact title match in linked/
  // 3. If no match, check aliases in link-info.md
  // 4. If single match: insert [[target]] or [[target|selection]]
  // 5. If multiple matches: return disambiguation options
  // 6. If no match: create future link [[selection]]
}
```

### 11.4.2 Future Links Registry Format

```markdown
# Future Links

```FUTURE
title	aliases	seed_reason	first_seen
Net Present Value	NPV	Referenced but no note exists	SRC_00042@L000133
Machine Learning	ML	Manual user link	SRC_00055@L000042
```
```

### 11.4.3 TextSelection Interface

```typescript
interface TextSelection {
  notePath: string;           // Which linked/ note
  lineId: string;             // Line containing selection
  selectedText: string;       // The selected text
  charStart: number;          // Start position in line
  charEnd: number;            // End position in line
}
```

---

## 11.5 Isolation Requirements

- **Inputs required**: User selection, existing note titles, link-info aliases
- **Outputs produced**: Linked text, updated future-links.md if applicable
- **No forward dependencies**: Confirmed

---

## 11.6 Gap Checklist

- [ ] Is selection normalized consistently?
- [ ] Are aliases from link-info correctly loaded?
- [ ] Does future-links.md parse correctly?

---

## 11.7 Gate Checklist

- [ ] Exact title matches link correctly
- [ ] Alias matches link to canonical title
- [ ] Multiple matches return options
- [ ] No match creates future link
- [ ] Future link is added to registry

---

## 11.8 Verification Tests

### Unit Tests
- [ ] `stage6-matcher.test.ts`: Exact match
- [ ] `stage6-matcher.test.ts`: Alias match
- [ ] `stage6-matcher.test.ts`: Multiple matches
- [ ] `future-links.test.ts`: Parse registry
- [ ] `future-links.test.ts`: Add new link

### Integration Tests
- [ ] `stage6.test.ts`: Full make-link workflow

---

## 11.9 Test Results

| Test ID | Status | Notes |
|---------|--------|-------|
| Exact match | ⬜ Pending | |
| Alias match | ⬜ Pending | |
| Multiple matches | ⬜ Pending | |
| Parse registry | ⬜ Pending | |
| Add link | ⬜ Pending | |
| Full workflow | ⬜ Pending | |

---

## 11.10 Completion Criteria

- [ ] All deliverables marked `[x]`
- [ ] All gap/gate items passing
- [ ] All tests passing

> Proceed to Phase 12 only after all completion criteria are satisfied.
