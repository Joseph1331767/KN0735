# vault_compiler_phase_10_stage5.md

> Implement LLM Stage 5 — generate content for "future links" (dead-end links) on user request.

---

## 10.1 Purpose

When a user clicks a dead-end link (a link to a note that doesn't exist), the UI offers a "Generate" option. This phase implements that workflow: the LLM generates content based on context, user settings, and optional prompts.

---

## 10.2 Scope (IN / OUT)

### IN
- Generation prompt construction with context
- Length settings (low/mid/high)
- Allow-links toggle
- Output modes: new note vs. append section
- Optional user prompt integration
- Bounded generated blocks (BEGIN/END markers)

### OUT
- New notes in `linked/` or appended sections with markers

---

## 10.3 Deliverables

- [ ] [D10-01] Create `/src/stages/stage5.ts`
  - [ ] `generateContent(request: GenerationRequest, provider: ILLMProvider): Promise<GenerationResult>`
- [ ] [D10-02] Create `/src/stages/stage5-prompt.ts`
  - [ ] Build generation prompt
  - [ ] Include context excerpts
  - [ ] Apply length/link settings
- [ ] [D10-03] Create `/src/types/generation.ts`
  - [ ] `GenerationRequest` interface
  - [ ] `GenerationResult` interface
  - [ ] `GenerationMode` enum (new_file | append_section)
- [ ] [D10-04] Create `/src/generation/writer.ts`
  - [ ] `writeNewNote(title: string, content: string, vaultPath: string): void`
  - [ ] `appendSection(notePath: string, content: string, insertPoint: string): void`
- [ ] [D10-05] Create `/src/generation/markers.ts`
  - [ ] Generate BEGIN/END markers for generated content
  - [ ] Version tracking in markers
- [ ] [D10-06] Write Stage 5 tests

---

## 10.4 Implementation Details

### 10.4.1 Generation Prompt Template

```text
Generate an Obsidian Markdown note or section for the target concept.

Settings:
- length: low|mid|high
- allow_links: true|false
- mode: new_file|append_section
- optional_user_prompt: "{user_text_or_empty}"

Rules:
- Do not rewrite existing target notes unless mode=append_section and only within a bounded generated block.
- If you do not know something, state it as unknown.
- If you speculate, label it "Hypothesis".

Context provided:
- excerpts from raw/ and linked/ that mention the concept
- related concept titles already present
- any existing hover summary if present

OUTPUT:
Return ONLY Markdown content appropriate to the selected mode.
```

### 10.4.2 GenerationRequest Interface

```typescript
interface GenerationRequest {
  conceptTitle: string;
  length: 'low' | 'mid' | 'high';
  allowLinks: boolean;
  mode: 'new_file' | 'append_section';
  targetNote?: string;        // For append mode
  insertPoint?: string;       // Line ID or 'end'
  userPrompt?: string;
  context: string[];          // Relevant excerpts
}
```

### 10.4.3 Generated Block Markers

```markdown
<!--BEGIN:GENERATED:Net Present Value:v1-->
## Net Present Value
...generated content...
<!--END:GENERATED:Net Present Value:v1-->
```

---

## 10.5 Isolation Requirements

- **Inputs required**: Concept title, context from vault, user settings
- **Outputs produced**: New note or appended section with markers
- **No forward dependencies**: Confirmed

---

## 10.6 Gap Checklist

- [ ] Are generated blocks replaceable on regeneration?
- [ ] Does append mode find the correct insertion point?
- [ ] Are line IDs assigned to new content?

---

## 10.7 Gate Checklist

- [ ] Generation produces valid Markdown
- [ ] New notes have correct frontmatter
- [ ] Appended sections have BEGIN/END markers
- [ ] Line IDs are assigned to generated content

---

## 10.8 Verification Tests

### Unit Tests
- [ ] `stage5-prompt.test.ts`: Prompt construction
- [ ] `writer.test.ts`: New note creation
- [ ] `writer.test.ts`: Section append
- [ ] `markers.test.ts`: Marker generation

### Integration Tests
- [ ] `stage5.test.ts`: Full generation workflow

---

## 10.9 Test Results

| Test ID | Status | Notes |
|---------|--------|-------|
| Prompt construction | ⬜ Pending | |
| New note | ⬜ Pending | |
| Section append | ⬜ Pending | |
| Markers | ⬜ Pending | |
| Full workflow | ⬜ Pending | |

---

## 10.10 Completion Criteria

- [ ] All deliverables marked `[x]`
- [ ] All gap/gate items passing
- [ ] All tests passing

> Proceed to Phase 11 only after all completion criteria are satisfied.
