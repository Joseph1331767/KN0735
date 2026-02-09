# vault_compiler_phase_08_stage3.md

> Implement LLM Stage 3 — review patched notes and propose corrections, additions, or removals.

---

## 08.1 Purpose

This phase provides a second-pass refinement. After initial linking, the LLM reviews the patched `linked/` notes alongside prior analyses to catch missed concepts, detect overlinking, identify conflicts, and propose corrections.

---

## 08.2 Scope (IN / OUT)

### IN
- Stage 3 prompt with linked notes and prior outputs
- Additional insertion proposals
- Removal proposals (clearly incorrect links)
- Conflict detection (duplicates, alias collisions)

### OUT
- Apply refinements via patch engine
- Conflict report for audit

---

## 08.3 Deliverables

- [ ] [D08-01] Create `/src/stages/stage3.ts`
  - [ ] `runStage3(linkedNotes: Note[], priorResults: RuntimeState, provider: ILLMProvider): Promise<Stage3Result>`
- [ ] [D08-02] Create `/src/stages/stage3-prompt.ts`
  - [ ] Build Stage 3 prompt from template
  - [ ] Include linked note excerpts
  - [ ] Include prior stage outputs summary
- [ ] [D08-03] Create `/src/stages/stage3-parser.ts`
  - [ ] Parse additions, removals, conflicts
- [ ] [D08-04] Create `/src/types/refinement.ts`
  - [ ] `RefinementAddition` interface
  - [ ] `RefinementRemoval` interface
  - [ ] `RefinementConflict` interface
- [ ] [D08-05] Update `/src/patcher/engine.ts`
  - [ ] Support link removal
  - [ ] `removeLink(line: string, existingLink: string): string`
- [ ] [D08-06] Write Stage 3 tests

---

## 08.4 Implementation Details

### 08.4.1 Stage 3 Prompt Template

```text
Second pass refinement.

Given:
- linked notes (with inserted links)
- previous analyses and link plan results

Return:
- additional_insertions
- removals (only when clearly incorrect)
- conflicts (duplicates, ambiguous titles, alias collisions)

Rules:
- Do not suggest rewriting text.
- Only propose deterministic insertions/removals by line_id and match_text.

INPUT:
{linked_notes_or_excerpts}
{previous_stage_outputs}
```

### 08.4.2 Stage3Result Interface

```typescript
interface Stage3Result {
  additional_insertions: LinkInsertion[];
  removals: LinkRemoval[];
  conflicts: ConflictReport[];
}

interface LinkRemoval {
  internal_name: string;
  line_id: string;
  existing_link: string;      // The [[link]] to remove
  reason: string;
}

interface ConflictReport {
  type: 'duplicate' | 'ambiguous_title' | 'alias_collision';
  details: string;
  affected_notes: string[];
}
```

### 08.4.3 Link Removal Protocol

```typescript
function removeLink(line: string, existingLink: string): string {
  // Find [[existingLink]] or [[existingLink|display]]
  // Replace with the display text (or link title if no display)
  // Preserve line ID
  return modifiedLine;
}
```

---

## 08.5 Isolation Requirements

- **Inputs required**: Phase 07 patched `linked/` notes, Phase 05-06 results
- **Outputs produced**: `Stage3Result` with refinements applied via patcher
- **No forward dependencies**: Confirmed

---

## 08.6 Gap Checklist

- [ ] Are removals truly justified (not just preference)?
- [ ] Are conflicts clearly categorized?
- [ ] Does the patcher handle removal correctly?

---

## 08.7 Gate Checklist

- [ ] Stage 3 produces valid refinement proposals
- [ ] Additional insertions are applied successfully
- [ ] Removals restore original text correctly
- [ ] Conflicts are logged for human review

---

## 08.8 Verification Tests

### Unit Tests
- [ ] `stage3-prompt.test.ts`: Prompt construction
- [ ] `stage3-parser.test.ts`: Parse refinements
- [ ] `removal.test.ts`: Link removal

### Integration Tests
- [ ] `stage3.test.ts`: Full refinement cycle

---

## 08.9 Test Results

| Test ID | Status | Notes |
|---------|--------|-------|
| Prompt construction | ⬜ Pending | |
| Parse refinements | ⬜ Pending | |
| Link removal | ⬜ Pending | |
| Full cycle | ⬜ Pending | |

---

## 08.10 Completion Criteria

- [ ] All deliverables marked `[x]`
- [ ] All gap checklist items answered affirmatively
- [ ] All gate checklist items passing
- [ ] All verification tests passing

> Proceed to Phase 09 only after all completion criteria are satisfied.
