# vault_compiler_phase_18_integration.md

> Comprehensive integration testing across the full pipeline.

---

## 18.1 Purpose

This phase validates the entire system end-to-end. It ensures all components work together correctly when processing real-world input through the full pipeline.

---

## 18.2 Scope (IN / OUT)

### IN
- End-to-end ingestion → vault export tests
- Multi-format input test suite
- LLM mock/stub for deterministic testing
- Patch engine correctness validation
- UI workflow tests

### OUT
- Validated, tested system

---

## 18.3 Deliverables

- [ ] [D18-01] Create `/src/tests/integration/e2e.test.ts`
  - [ ] Full pipeline: files → vault
  - [ ] Verify all folders created
  - [ ] Verify links inserted correctly
- [ ] [D18-02] Create `/src/tests/fixtures/`
  - [ ] Sample .txt, .md, .docx, .pdf files
  - [ ] Expected output vaults
- [ ] [D18-03] Create `/src/tests/mocks/llm-mock.ts`
  - [ ] Deterministic LLM responses
  - [ ] Configurable for different test scenarios
- [ ] [D18-04] Create `/src/tests/integration/ui.test.ts`
  - [ ] Upload flow
  - [ ] Browser navigation
  - [ ] Context menu actions
- [ ] [D18-05] Create `/src/tests/integration/generation.test.ts`
  - [ ] Generate content workflow
  - [ ] Verify output format
- [ ] [D18-06] Document test coverage
  - [ ] Coverage report generation
  - [ ] Minimum coverage thresholds

---

## 18.4 Implementation Details

### 18.4.1 E2E Test Flow

```typescript
describe('E2E Pipeline', () => {
  it('should compile a vault from mixed inputs', async () => {
    // 1. Ingest test fixtures
    // 2. Run full compile
    // 3. Verify raw/ notes exist with line IDs
    // 4. Verify linked/ notes have wikilinks
    // 5. Verify internal/ files exist
    // 6. Verify assets/ organized correctly
  });
});
```

### 18.4.2 Test Fixtures

```
/src/tests/fixtures/
├── input/
│   ├── sample.txt
│   ├── document.docx
│   ├── report.pdf
│   └── notes.zip
└── expected/
    └── sample-vault/
        ├── raw/
        ├── linked/
        ├── assets/
        └── internal/
```

---

## 18.5 Gate Checklist

- [ ] All E2E tests pass
- [ ] Coverage meets threshold (e.g., 80%)
- [ ] No regressions from previous phases
- [ ] UI tests pass

---

## 18.6 Test Results

| Test ID | Status | Notes |
|---------|--------|-------|
| E2E pipeline | ⬜ Pending | |
| UI workflow | ⬜ Pending | |
| Generation | ⬜ Pending | |
| Coverage | ⬜ Pending | |

---

## 18.7 Completion Criteria

- [ ] All deliverables and tests complete

> Proceed to Phase 19 only after all completion criteria are satisfied.
