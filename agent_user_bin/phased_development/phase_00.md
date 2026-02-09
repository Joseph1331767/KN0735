# vault_compiler_phase_00_foundation.md

> Establish project structure, core TypeScript types, and abstract interfaces that all subsequent phases depend on.

---

## 00.1 Purpose

This phase creates the foundation upon which the entire vault compiler is built. It defines the type system for vault structures, line addressing, LLM provider abstraction, and storage interfaces. Without this foundation, no other phase can begin.

---

## 00.2 Scope (IN / OUT)

### IN
- Project scaffolding (Vite + TypeScript + Node.js)
- Core type definitions for vault structure
- Line-ID system types
- Abstract LLM provider interface
- Abstract storage interface
- Error types and logging contracts
- Build and test configuration

### OUT
- Actual LLM provider implementations — Phase 04
- Actual storage implementations — Phase 13
- UI components — Phases 14-16

---

## 00.3 Deliverables

- [ ] [D00-01] Initialize Vite + TypeScript project
  - [ ] `npm create vite@latest vault-compiler -- --template vanilla-ts`
  - [ ] Configure for Node.js backend + Vite frontend
  - [ ] Set up dual entry points (lib + cli)
- [ ] [D00-02] Create `/src/types/vault.ts`
  - [ ] `VaultConfig` interface
  - [ ] `NoteMetadata` interface
  - [ ] `AssetRef` interface
  - [ ] `VaultStructure` type
- [ ] [D00-03] Create `/src/types/line-id.ts`
  - [ ] `LineId` type (e.g., `L000173`)
  - [ ] `AddressedLine` interface
  - [ ] `BlockIdPattern` constant
- [ ] [D00-04] Create `/src/types/llm.ts`
  - [ ] `LLMRequest` interface
  - [ ] `LLMResponse` interface
  - [ ] `ConceptCandidate` interface
  - [ ] `LinkInsertion` interface
- [ ] [D00-05] Create `/src/interfaces/llm-provider.ts`
  - [ ] Abstract `ILLMProvider` interface
  - [ ] `complete(request: LLMRequest): Promise<LLMResponse>`
- [ ] [D00-06] Create `/src/interfaces/storage.ts`
  - [ ] Abstract `IStorage` interface
  - [ ] `read`, `write`, `exists`, `list` methods
- [ ] [D00-07] Create `/src/types/errors.ts`
  - [ ] `VaultCompilerError` base class
  - [ ] `IngestionError`, `ConversionError`, `PatchError` subclasses
- [ ] [D00-08] Create `/src/utils/logger.ts`
  - [ ] Logging contract (info, warn, error, debug)
  - [ ] Structured log format
- [ ] [D00-09] Configure Vitest for testing
  - [ ] `vitest.config.ts`
  - [ ] Sample test file

---

## 00.4 Implementation Details

### 00.4.1 Project Structure

```
vault-compiler/
├── package.json
├── vite.config.ts
├── vitest.config.ts
├── tsconfig.json
├── src/
│   ├── types/
│   │   ├── vault.ts
│   │   ├── line-id.ts
│   │   ├── llm.ts
│   │   └── errors.ts
│   ├── interfaces/
│   │   ├── llm-provider.ts
│   │   └── storage.ts
│   ├── utils/
│   │   └── logger.ts
│   └── index.ts
├── bin/
│   └── cli.ts (stub)
└── tests/
    └── types.test.ts
```

### 00.4.2 VaultConfig Interface

```typescript
interface VaultConfig {
  vaultRoot: string;          // Absolute path to vault folder
  rawDir: string;             // Default: 'raw'
  assetsDir: string;          // Default: 'assets'
  linkedDir: string;          // Default: 'linked'
  internalDir: string;        // Default: 'internal'
}
```

### 00.4.3 LineId System

```typescript
// Pattern: ^L followed by 6 digits
const BLOCK_ID_PATTERN = /\^L(\d{6})$/;

type LineId = `L${string}`;  // e.g., 'L000173'

interface AddressedLine {
  lineId: LineId;
  content: string;           // Full line content including ^L######
  lineNumber: number;        // 1-indexed position in file
}
```

### 00.4.4 ILLMProvider Interface

```typescript
interface ILLMProvider {
  complete(request: LLMRequest): Promise<LLMResponse>;
  validateApiKey(): Promise<boolean>;
}
```

---

## 00.5 Isolation Requirements

- **Inputs required**: None (this is the foundation)
- **Outputs produced**: Type definitions and interfaces for all subsequent phases
- **No forward dependencies**: Confirmed

---

## 00.6 Gap Checklist

- [ ] Are all vault folder names configurable?
- [ ] Does LineId type enforce the 6-digit format?
- [ ] Is the LLM provider interface generic enough for any provider?
- [ ] Is the storage interface platform-agnostic?

---

## 00.7 Gate Checklist

- [ ] Project compiles with `npm run build`
- [ ] All type files export correctly from `src/index.ts`
- [ ] Vitest runs successfully with sample test
- [ ] No TypeScript errors in strict mode

---

## 00.8 Verification Tests

### Unit Tests
- [ ] `types.test.ts`: Validate VaultConfig defaults
- [ ] `types.test.ts`: Validate LineId pattern matching
- [ ] `types.test.ts`: Validate error class inheritance

### Integration Tests
- [ ] None for this phase (foundation only)

---

## 00.9 Test Results

| Test ID | Status | Notes |
|---------|--------|-------|
| VaultConfig defaults | ⬜ Pending | |
| LineId pattern | ⬜ Pending | |
| Error inheritance | ⬜ Pending | |
| Build succeeds | ⬜ Pending | |

---

## 00.10 Completion Criteria

This phase is DONE when all of the following are true:

- [ ] All deliverables marked `[x]`
- [ ] All gap checklist items answered affirmatively
- [ ] All gate checklist items passing
- [ ] All verification tests passing
- [ ] Test results table updated with outcomes

> Proceed to Phase 01 only after all completion criteria are satisfied.
