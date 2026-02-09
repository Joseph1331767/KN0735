# vault_compiler_phase_06_stage2.md

> Implement LLM Stage 2 — aggregate concept candidates and produce a global link insertion plan.

---

## 06.1 Purpose

This phase takes all Stage 1 results and produces a global link plan. The LLM resolves canonical titles, identifies aliases, decides which occurrences to link, and flags "future links" (concepts that should become notes but don't exist yet).

---

## 06.2 Scope (IN / OUT)

### IN
- Stage 2 prompt with all Stage 1 results
- Canonical title resolution
- Alias/surface form mapping
- Link insertion plan generation
- Future links identification

### OUT
- Deterministic patching — Phase 07
- Future links registry — Phase 11

---

## 06.3 Deliverables

- [ ] [D06-01] Create `/src/stages/stage2.ts`
  - [ ] `runStage2(stage1Results: Stage1Result[], provider: ILLMProvider): Promise<Stage2Result>`
  - [ ] Handle large result sets (summarization if needed)
- [ ] [D06-02] Create `/src/stages/stage2-prompt.ts`
  - [ ] Build Stage 2 prompt from template
  - [ ] Include all Stage 1 concept candidates
- [ ] [D06-03] Create `/src/stages/stage2-parser.ts`
  - [ ] Parse link insertion plan
  - [ ] Validate all required fields
- [ ] [D06-04] Create `/src/types/link-plan.ts`
  - [ ] `LinkInsertion` interface
  - [ ] `FutureLink` interface
  - [ ] `LinkPlan` aggregate type
- [ ] [D06-05] Update `/src/runtime/state.ts`
  - [ ] Store Stage 2 results
- [ ] [D06-06] Write Stage 2 tests

---

## 06.4 Implementation Details

### 06.4.1 Stage 2 Prompt Template

```text
You are given per-file concept candidates with evidence.

Build a global link insertion plan:
Each insertion must specify:
(internal_name, line_id, match_text, occurrence_index, target_title, display_text).

Also produce future_links: concepts that do not yet have notes.

Constraints:
- match_text must be copied verbatim from evidence.
- occurrence_index is 0-based for the specific addressed line.
- Avoid insertions inside existing links or code spans.

INPUT_ANALYSES:
{all_stage_one_results}
```

### 06.4.2 LinkInsertion Interface

```typescript
interface LinkInsertion {
  internal_name: string;      // Target note's internal name
  line_id: string;            // e.g., "L000173"
  match_text: string;         // Exact verbatim text to replace
  occurrence_index: number;   // 0-based occurrence on that line
  target_title: string;       // [[target_title]]
  display_text: string;       // [[target|display_text]] or empty
}
```

### 06.4.3 FutureLink Interface

```typescript
interface FutureLink {
  title: string;              // Proposed note title
  aliases: string[];          // Alternative surface forms
  seed_reason: string;        // Why this should be a note
  first_seen: string;         // internal_name@line_id
}
```

### 06.4.4 Stage2Result Interface

```typescript
interface Stage2Result {
  insertions: LinkInsertion[];
  future_links: FutureLink[];
  canonical_titles: Map<string, string>;  // alias -> canonical
}
```

---

## 06.5 Isolation Requirements

- **Inputs required**: Phase 05 `Stage1Result[]`
- **Outputs produced**: `Stage2Result` with link plan for Phase 07
- **No forward dependencies**: Confirmed

---

## 06.6 Gap Checklist

- [ ] Are duplicate insertions (same location) deduplicated?
- [ ] Are alias collisions detected and flagged?
- [ ] Are occurrence_index values correct for each line?
- [ ] Are future links distinct from existing note titles?

---

## 06.7 Gate Checklist

- [ ] Stage 2 produces a valid link plan
- [ ] All insertions have valid (internal_name, line_id) pairs
- [ ] All match_text values appear in evidence
- [ ] Future links have non-empty titles
- [ ] No obvious conflicts in output

---

## 06.8 Verification Tests

### Unit Tests
- [ ] `stage2-prompt.test.ts`: Prompt construction
- [ ] `stage2-parser.test.ts`: Valid plan parsing
- [ ] `stage2-parser.test.ts`: Handle empty results
- [ ] `link-plan.test.ts`: Insertion validation

### Integration Tests
- [ ] `stage2.test.ts`: Full Stage 2 with mock LLM

---

## 06.9 Test Results

| Test ID | Status | Notes |
|---------|--------|-------|
| Prompt construction | ⬜ Pending | |
| Valid parsing | ⬜ Pending | |
| Empty results | ⬜ Pending | |
| Insertion validation | ⬜ Pending | |
| Full Stage 2 | ⬜ Pending | |

---

## 06.10 Completion Criteria

This phase is DONE when all of the following are true:

- [ ] All deliverables marked `[x]`
- [ ] All gap checklist items answered affirmatively
- [ ] All gate checklist items passing
- [ ] All verification tests passing
- [ ] Test results table updated with outcomes

> Proceed to Phase 07 only after all completion criteria are satisfied.
