# vault_compiler_phase_07_patch_engine.md

> Build the core deterministic patching system that applies LLM plans mechanically with strict safety constraints.

---

## 07.1 Purpose

This is the heart of correctness. The patch engine takes LLM-generated link plans and applies them mechanically to `linked/` notes. It enforces non-destructive editing, detects forbidden spans (existing links, code blocks), and preserves line IDs exactly.

---

## 07.2 Scope (IN / OUT)

### IN
- Line-ID addressing (`^L######` lookup)
- Substring matching with occurrence index
- Forbidden span detection (existing links, code spans, fenced blocks)
- Wikilink insertion (`[[target]]` / `[[target|display]]`)
- Non-destructive editing rules
- `linked/` creation from `raw/` copy (if not exists)

### OUT
- Stage 3 refinement — Phase 08
- Generation workflows — Phases 10-11

---

## 07.3 Deliverables

- [ ] [D07-01] Create `/src/patcher/line-locator.ts`
  - [ ] `findLineById(content: string, lineId: string): LineLocation | null`
  - [ ] Returns line index, content, and position
- [ ] [D07-02] Create `/src/patcher/forbidden-spans.ts`
  - [ ] Detect existing `[[wikilinks]]`
  - [ ] Detect inline code (backticks)
  - [ ] Detect fenced code blocks (track state across lines)
  - [ ] Detect URLs
  - [ ] `isForbiddenSpan(line: string, start: number, end: number): boolean`
- [ ] [D07-03] Create `/src/patcher/matcher.ts`
  - [ ] `findOccurrence(line: string, matchText: string, index: number): MatchResult`
  - [ ] Exact substring matching
  - [ ] Handle occurrence_index correctly
- [ ] [D07-04] Create `/src/patcher/inserter.ts`
  - [ ] `insertLink(line: string, match: MatchResult, target: string, display: string): string`
  - [ ] Generate `[[target]]` or `[[target|display]]`
  - [ ] Preserve line ID at end
- [ ] [D07-05] Create `/src/patcher/engine.ts`
  - [ ] `applyLinkPlan(vaultPath: string, plan: LinkPlan): Promise<PatchResult>`
  - [ ] Process each insertion
  - [ ] Skip forbidden spans (log as conflict)
  - [ ] Track successes and failures
- [ ] [D07-06] Create `/src/patcher/validator.ts`
  - [ ] Pre-patch validation
  - [ ] Post-patch verification (line IDs preserved)
- [ ] [D07-07] Write patcher tests

---

## 07.4 Implementation Details

### 07.4.1 Link Insertion Algorithm

```typescript
function applyInsertion(
  noteContent: string,
  insertion: LinkInsertion
): { content: string; success: boolean; reason?: string } {
  // 1. Find line by ^L###### pattern
  // 2. Validate match_text exists on that line
  // 3. Find occurrence_index-th occurrence
  // 4. Check if span is forbidden
  // 5. Replace match_text with [[target|display]]
  // 6. Preserve trailing ^L######
  // 7. Return modified content
}
```

### 07.4.2 Forbidden Span Detection

```typescript
interface SpanCheck {
  isExistingLink: boolean;
  isInlineCode: boolean;
  isInFencedBlock: boolean;
  isInUrl: boolean;
}

function checkSpan(
  content: string,
  lineIndex: number,
  charStart: number,
  charEnd: number
): SpanCheck;
```

### 07.4.3 Wikilink Formatting

```typescript
function formatWikilink(target: string, display: string, matchText: string): string {
  // If display is empty or equals target and equals matchText (case-insensitive):
  //   return `[[${target}]]`
  // Otherwise:
  //   return `[[${target}|${display}]]`
}
```

### 07.4.4 PatchResult Interface

```typescript
interface PatchResult {
  totalInsertions: number;
  successful: number;
  skipped: number;            // Forbidden spans
  failed: number;             // Match not found
  conflicts: PatchConflict[];
  errors: PatchError[];
}

interface PatchConflict {
  insertion: LinkInsertion;
  reason: 'existing_link' | 'code_span' | 'fenced_block' | 'url';
}

interface PatchError {
  insertion: LinkInsertion;
  reason: 'line_not_found' | 'match_not_found' | 'occurrence_not_found';
}
```

---

## 07.5 Isolation Requirements

- **Inputs required**: Phase 06 `LinkPlan`, Phase 03 vault with `linked/` notes
- **Outputs produced**: Patched `linked/` notes, `PatchResult` for audit
- **No forward dependencies**: Confirmed

---

## 07.6 Gap Checklist

- [ ] Are line IDs always preserved after patching?
- [ ] Are nested links (link within link) prevented?
- [ ] Is fenced block state tracked correctly across lines?
- [ ] Does occurrence_index work for repeated phrases?

---

## 07.7 Gate Checklist

- [ ] Patch engine finds lines by ID correctly
- [ ] Match text is found and replaced
- [ ] Forbidden spans are correctly detected and skipped
- [ ] Line IDs remain intact after all edits
- [ ] No content is lost or duplicated
- [ ] PatchResult accurately reports outcomes

---

## 07.8 Verification Tests

### Unit Tests
- [ ] `line-locator.test.ts`: Find lines by ID
- [ ] `forbidden-spans.test.ts`: Detect existing links
- [ ] `forbidden-spans.test.ts`: Detect code spans
- [ ] `forbidden-spans.test.ts`: Detect fenced blocks
- [ ] `matcher.test.ts`: Find correct occurrence
- [ ] `inserter.test.ts`: Format wikilinks correctly

### Integration Tests
- [ ] `engine.test.ts`: Apply multiple insertions
- [ ] `engine.test.ts`: Handle conflicts gracefully
- [ ] `engine.test.ts`: Verify line IDs preserved

---

## 07.9 Test Results

| Test ID | Status | Notes |
|---------|--------|-------|
| Find lines by ID | ⬜ Pending | |
| Detect existing links | ⬜ Pending | |
| Detect code spans | ⬜ Pending | |
| Detect fenced blocks | ⬜ Pending | |
| Find occurrence | ⬜ Pending | |
| Format wikilinks | ⬜ Pending | |
| Apply insertions | ⬜ Pending | |
| Handle conflicts | ⬜ Pending | |
| Line IDs preserved | ⬜ Pending | |

---

## 07.10 Completion Criteria

This phase is DONE when all of the following are true:

- [ ] All deliverables marked `[x]`
- [ ] All gap checklist items answered affirmatively
- [ ] All gate checklist items passing
- [ ] All verification tests passing
- [ ] Test results table updated with outcomes

> Proceed to Phase 08 only after all completion criteria are satisfied.
