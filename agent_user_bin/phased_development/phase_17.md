# vault_compiler_phase_17_edge_cases.md

> Address edge cases, overlinking control, and stability constraints.

---

## 17.1 Purpose

This phase hardens the system against edge cases and ensures stable behavior under all conditions: large files, overlinking, substring hazards, and user edits.

---

## 17.2 Scope (IN / OUT)

### IN
- Large file chunking with line-ID alignment
- Overlinking density limits
- Substring matching hazards (word boundaries, punctuation)
- User edit resilience (line-ID drift handling)
- Raw vs. linked lifecycle enforcement

### OUT
- Hardened, production-ready system

---

## 17.3 Deliverables

- [ ] [D17-01] Update `/src/llm/chunking.ts`
  - [ ] Ensure chunks align with line IDs
  - [ ] Handle edge cases (very long lines)
- [ ] [D17-02] Create `/src/patcher/density-limiter.ts`
  - [ ] Max links per line
  - [ ] Max links per N lines
  - [ ] No duplicate target links in same paragraph
- [ ] [D17-03] Create `/src/patcher/word-boundary.ts`
  - [ ] Optional word-boundary enforcement
  - [ ] Avoid "AI" inside "MAINTAIN"
- [ ] [D17-04] Create `/src/patcher/drift-handler.ts`
  - [ ] Detect missing line IDs
  - [ ] Log and skip (don't crash)
- [ ] [D17-05] Enforce raw/ immutability
  - [ ] Patcher never touches raw/
  - [ ] Validation checks
- [ ] [D17-06] Write edge case tests
  - [ ] Very large files
  - [ ] Overlinking scenarios
  - [ ] Matching hazards
  - [ ] Missing line IDs

---

## 17.4 Implementation Details

### 17.4.1 Density Limiter Config

```typescript
interface DensityConfig {
  maxLinksPerLine: number;       // Default: 3
  maxLinksPerParagraph: number;  // Default: 10
  deduplicateTargets: boolean;   // Default: true
}
```

### 17.4.2 Word Boundary Matching

```typescript
function isWordBoundary(text: string, position: number): boolean {
  // Check if position is at a word boundary
  // (start/end of string, or adjacent to non-alphanumeric)
}
```

---

## 17.5 Gate Checklist

- [ ] Large files chunk correctly
- [ ] Overlinking prevented
- [ ] Word boundary matching works
- [ ] Missing line IDs don't crash

---

## 17.6 Test Results

| Test ID | Status | Notes |
|---------|--------|-------|
| Large files | ⬜ Pending | |
| Overlinking | ⬜ Pending | |
| Word boundary | ⬜ Pending | |
| Drift handling | ⬜ Pending | |

---

## 17.7 Completion Criteria

- [ ] All deliverables and tests complete

> Proceed to Phase 18 only after all completion criteria are satisfied.
