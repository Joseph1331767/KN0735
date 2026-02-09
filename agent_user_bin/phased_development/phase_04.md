# vault_compiler_phase_04_llm_provider.md

> Implement the LLM provider abstraction and prompt assembly system for the 6-stage orchestration.

---

## 04.1 Purpose

This phase creates the LLM communication layer. It abstracts away specific LLM providers (OpenAI, Anthropic, local models) behind a unified interface, and builds the prompt assembly system that constructs stage-specific prompts with conditional injections based on content type.

---

## 04.2 Scope (IN / OUT)

### IN
- LLM provider interface implementation
- System prompt base policy
- Conditional injection system (code-heavy, legal, etc.)
- Prompt template engine
- Token budgeting and chunking strategy
- Response parsing and validation

### OUT
- Actual stage execution — Phases 05-11
- Deterministic patching — Phase 07

---

## 04.3 Deliverables

- [ ] [D04-01] Create `/src/llm/provider.ts`
  - [ ] `OpenAIProvider` implementation
  - [ ] `AnthropicProvider` implementation (optional)
  - [ ] Provider factory function
- [ ] [D04-02] Create `/src/llm/prompts/system.ts`
  - [ ] Base system prompt (verbatim from spec)
  - [ ] Hard rules enforcement
- [ ] [D04-03] Create `/src/llm/prompts/injections.ts`
  - [ ] Code-heavy injection
  - [ ] Legal text injection
  - [ ] General document injection
  - [ ] Injection selector by content type
- [ ] [D04-04] Create `/src/llm/prompts/templates.ts`
  - [ ] Stage 1 template (per-file analysis)
  - [ ] Stage 2 template (global linking)
  - [ ] Stage 3 template (refinement)
  - [ ] Stage 4 template (summaries)
  - [ ] Stage 5 template (generation)
- [ ] [D04-05] Create `/src/llm/chunking.ts`
  - [ ] Token estimation (chars/4 approximation or tiktoken)
  - [ ] Chunk by line-ID boundaries
  - [ ] Ensure chunks don't split semantic units
- [ ] [D04-06] Create `/src/llm/parser.ts`
  - [ ] JSON response parsing
  - [ ] Schema validation
  - [ ] Error recovery for malformed responses
- [ ] [D04-07] Create `/src/llm/index.ts`
  - [ ] Unified LLM orchestration interface
- [ ] [D04-08] Write LLM provider tests (with mocks)

---

## 04.4 Implementation Details

### 04.4.1 System Prompt (Base Policy)

```text
You are a planning engine for building and refining an Obsidian-style Markdown vault.

Hard rules:
- Never rewrite or reformat the source note content. You may only reference it by (note internal_name, line_id) and by exact substrings that appear verbatim on that line.
- When you propose a link insertion, you must provide:
  (internal_name, line_id, match_text, occurrence_index, target_title, display_text).
  match_text must appear verbatim in the addressed line.
- If uncertain, reduce confidence or omit the insertion rather than guessing.
- Any "reason" fields must be <= 100 characters.
- Output must match the requested output format exactly.
```

### 04.4.2 Conditional Injections

```typescript
const INJECTIONS = {
  code: `INJECTION: This is source code. Only propose concepts for major modules/APIs/classes. Avoid linking every identifier. Avoid linking inside code blocks.`,
  
  legal: `INJECTION: This is legal text. Prefer defined terms, parties, obligations, clause names. Avoid speculative interpretations.`,
  
  general: `INJECTION: This is general documentation. Identify key concepts, entities, and relationships.`
};
```

### 04.4.3 Chunking Strategy

```typescript
interface ChunkConfig {
  maxTokens: number;          // e.g., 4000 for context window safety
  overlapLines: number;       // Lines to include from previous chunk
}

function chunkByLineIds(
  lines: AddressedLine[],
  config: ChunkConfig
): AddressedLine[][];
```

### 04.4.4 Response Schema (Stage 1 Example)

```typescript
interface Stage1Response {
  internal_name: string;
  obsidian_title: string;
  compressed_notes: string;
  concept_candidates: {
    concept_title: string;
    reason: string;           // <= 100 chars
    evidence: {
      line_id: string;
      match_text: string;
    }[];
  }[];
}
```

---

## 04.5 Isolation Requirements

- **Inputs required**: Phase 00 interfaces (`ILLMProvider`, `LLMRequest`)
- **Outputs produced**: LLM orchestration layer for Phases 05-11
- **No forward dependencies**: Confirmed

---

## 04.6 Gap Checklist

- [ ] Is the provider interface generic enough for any LLM?
- [ ] Do injections cover all major content types?
- [ ] Does chunking respect line-ID boundaries?
- [ ] Is token estimation accurate enough for safety?

---

## 04.7 Gate Checklist

- [ ] Provider can make successful API call (with valid key)
- [ ] System prompt is correctly prepended to all requests
- [ ] Injections are applied based on content type
- [ ] Chunking produces valid chunks with no split lines
- [ ] Response parser handles JSON and validates schema

---

## 04.8 Verification Tests

### Unit Tests
- [ ] `provider.test.ts`: Mock provider returns expected format
- [ ] `prompts.test.ts`: System prompt construction
- [ ] `injections.test.ts`: Correct injection selection
- [ ] `chunking.test.ts`: Chunk boundaries respect line IDs
- [ ] `parser.test.ts`: Valid JSON parsing
- [ ] `parser.test.ts`: Invalid JSON error handling

### Integration Tests
- [ ] `llm.test.ts`: Full request/response cycle with mock

---

## 04.9 Test Results

| Test ID | Status | Notes |
|---------|--------|-------|
| Mock provider | ⬜ Pending | |
| System prompt | ⬜ Pending | |
| Injections | ⬜ Pending | |
| Chunking | ⬜ Pending | |
| JSON parsing | ⬜ Pending | |
| Full cycle | ⬜ Pending | |

---

## 04.10 Completion Criteria

This phase is DONE when all of the following are true:

- [ ] All deliverables marked `[x]`
- [ ] All gap checklist items answered affirmatively
- [ ] All gate checklist items passing
- [ ] All verification tests passing
- [ ] Test results table updated with outcomes

> Proceed to Phase 05 only after all completion criteria are satisfied.
