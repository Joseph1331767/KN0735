# vault_compiler_phase_05_stage1.md

> Implement LLM Stage 1 — analyze each raw note and extract concept candidates with evidence.

---

## 05.1 Purpose

This phase implements the first LLM stage: per-file analysis. The LLM reads each note from `raw/`, identifies concepts worth linking, and provides evidence (line IDs + exact match text) for where those concepts appear. Output is stored in runtime internal state, never in the vault.

---

## 05.2 Scope (IN / OUT)

### IN
- Stage 1 prompt construction per note
- LLM invocation for each raw note
- JSON response parsing and validation
- Concept candidate extraction with line-ID evidence
- Runtime internal state storage

### OUT
- Global linking plan — Phase 06
- Link insertion — Phase 07

---

## 05.3 Deliverables

- [ ] [D05-01] Create `/src/stages/stage1.ts`
  - [ ] `runStage1(note: RawNote, provider: ILLMProvider): Promise<Stage1Result>`
  - [ ] Handle chunking for large notes
  - [ ] Merge chunk results
- [ ] [D05-02] Create `/src/stages/stage1-prompt.ts`
  - [ ] Build Stage 1 prompt from template
  - [ ] Include note content with line IDs
- [ ] [D05-03] Create `/src/stages/stage1-parser.ts`
  - [ ] Parse Stage 1 JSON response
  - [ ] Validate required fields
  - [ ] Extract concept candidates
- [ ] [D05-04] Create `/src/runtime/state.ts`
  - [ ] `RuntimeState` class for internal storage
  - [ ] Store Stage 1 results keyed by internal_name
  - [ ] Memory-based (no persistence yet)
- [ ] [D05-05] Create `/src/stages/stage1-merger.ts`
  - [ ] Merge chunk results for large notes
  - [ ] Deduplicate concepts by title
  - [ ] Union evidence lists
- [ ] [D05-06] Write Stage 1 tests

---

## 05.4 Implementation Details

### 05.4.1 Stage 1 Prompt Template

```text
Read this source Markdown. Each line ends with a stable block ID like ^L000173.

Return a per-file analysis containing:
- internal_name
- obsidian_title (Obsidian-safe)
- compressed_notes (very concise)
- concept_candidates: each has
  - concept_title
  - reason (<=100 chars)
  - evidence: (line_id, match_text) where match_text appears verbatim on that line.

SOURCE:
{raw_note_markdown}
```

### 05.4.2 Stage1Result Interface

```typescript
interface Stage1Result {
  internal_name: string;
  obsidian_title: string;
  compressed_notes: string;
  concept_candidates: ConceptCandidate[];
}

interface ConceptCandidate {
  concept_title: string;
  reason: string;
  evidence: Evidence[];
}

interface Evidence {
  line_id: string;            // e.g., "L000173"
  match_text: string;         // Verbatim substring
}
```

### 05.4.3 Chunk Merging Protocol

```typescript
function mergeStage1Chunks(chunks: Stage1Result[]): Stage1Result {
  // Keep first internal_name and obsidian_title
  // Combine compressed_notes
  // Merge concept_candidates by title:
  //   - If same title, keep shortest reason
  //   - Union all evidence
  //   - Deduplicate evidence by line_id
}
```

### 05.4.4 Runtime State Structure

```typescript
class RuntimeState {
  private stage1Results: Map<string, Stage1Result>;
  private stage2Results: LinkPlan | null;
  // ... more stages

  setStage1(internalName: string, result: Stage1Result): void;
  getStage1(internalName: string): Stage1Result | undefined;
  getAllStage1(): Stage1Result[];
}
```

---

## 05.5 Isolation Requirements

- **Inputs required**: Phase 03 vault with `raw/` notes, Phase 04 LLM provider
- **Outputs produced**: `Stage1Result[]` for Phase 06
- **No forward dependencies**: Confirmed

---

## 05.6 Gap Checklist

- [ ] Are large notes correctly chunked?
- [ ] Are chunk results correctly merged?
- [ ] Is evidence validated against actual line content?
- [ ] Are duplicate concepts (same title) consolidated?

---

## 05.7 Gate Checklist

- [ ] Stage 1 runs successfully on a single note
- [ ] Stage 1 handles notes requiring multiple chunks
- [ ] All concept candidates have valid evidence
- [ ] Runtime state stores results correctly
- [ ] No LLM output is written to the vault

---

## 05.8 Verification Tests

### Unit Tests
- [ ] `stage1-prompt.test.ts`: Prompt construction
- [ ] `stage1-parser.test.ts`: Valid response parsing
- [ ] `stage1-parser.test.ts`: Invalid response handling
- [ ] `stage1-merger.test.ts`: Chunk merging
- [ ] `runtime-state.test.ts`: Store and retrieve

### Integration Tests
- [ ] `stage1.test.ts`: Full Stage 1 with mock LLM

---

## 05.9 Test Results

| Test ID | Status | Notes |
|---------|--------|-------|
| Prompt construction | ⬜ Pending | |
| Valid parsing | ⬜ Pending | |
| Invalid handling | ⬜ Pending | |
| Chunk merging | ⬜ Pending | |
| State storage | ⬜ Pending | |
| Full Stage 1 | ⬜ Pending | |

---

## 05.10 Completion Criteria

This phase is DONE when all of the following are true:

- [ ] All deliverables marked `[x]`
- [ ] All gap checklist items answered affirmatively
- [ ] All gate checklist items passing
- [ ] All verification tests passing
- [ ] Test results table updated with outcomes

> Proceed to Phase 06 only after all completion criteria are satisfied.
