# vault_compiler_phase_13_library.md

> Package the core pipeline as a headless, UI-agnostic library usable in browser, desktop, and server environments.

---

## 13.1 Purpose

This phase creates the public API surface for the vault compiler library. It packages all pipeline components into a clean interface that can be used by the UI, CLI, or third-party integrations without exposing internal details.

---

## 13.2 Scope (IN / OUT)

### IN
- Library entry points
- Settings interface (conversion, linking, generation)
- LLM provider injection
- Storage interface injection
- Vault output contract
- Platform-agnostic build

### OUT
- UI components — Phases 14-16
- CLI — Phase 19

---

## 13.3 Deliverables

- [ ] [D13-01] Create `/src/lib/index.ts`
  - [ ] Public API entry point
  - [ ] Export main `VaultCompiler` class
- [ ] [D13-02] Create `/src/lib/compiler.ts`
  - [ ] `VaultCompiler` class
  - [ ] `compile(input, options): Promise<VaultResult>`
  - [ ] `generateContent(request): Promise<GenerationResult>`
  - [ ] `makeLink(selection): LinkResult`
- [ ] [D13-03] Create `/src/lib/options.ts`
  - [ ] `CompilerOptions` interface
  - [ ] Defaults and validation
- [ ] [D13-04] Create `/src/lib/result.ts`
  - [ ] `VaultResult` interface
  - [ ] Success/failure diagnostics
- [ ] [D13-05] Update `package.json`
  - [ ] Library exports configuration
  - [ ] TypeScript declarations
- [ ] [D13-06] Write library tests

---

## 13.4 Implementation Details

### 13.4.1 VaultCompiler API

```typescript
class VaultCompiler {
  constructor(
    provider: ILLMProvider,
    storage: IStorage,
    options?: Partial<CompilerOptions>
  );

  async compile(
    input: string | string[],
    vaultPath: string
  ): Promise<VaultResult>;

  async generateContent(
    request: GenerationRequest
  ): Promise<GenerationResult>;

  makeLink(selection: TextSelection): LinkResult;
}
```

### 13.4.2 CompilerOptions

```typescript
interface CompilerOptions {
  // Conversion
  maxFileSizeMB: number;
  enableOCR: boolean;
  enableTranscription: boolean;
  
  // Linking
  linkDensity: 'low' | 'medium' | 'high';
  maxLinksPerLine: number;
  
  // Generation
  defaultLength: 'low' | 'mid' | 'high';
  allowLinksInGenerated: boolean;
}
```

---

## 13.5 Isolation Requirements

- **Inputs required**: All pipeline components from Phases 01-12
- **Outputs produced**: Clean public API for UI and CLI
- **No forward dependencies**: Confirmed

---

## 13.6 Gate Checklist

- [ ] Library exports compile correctly
- [ ] TypeScript declarations are generated
- [ ] API is documented with JSDoc
- [ ] No internal modules exposed

---

## 13.7 Verification Tests

- [ ] `lib.test.ts`: Full compile workflow
- [ ] `lib.test.ts`: Generate content
- [ ] `lib.test.ts`: Make link

---

## 13.8 Test Results

| Test ID | Status | Notes |
|---------|--------|-------|
| Compile | ⬜ Pending | |
| Generate | ⬜ Pending | |
| Make link | ⬜ Pending | |

---

## 13.9 Completion Criteria

- [ ] All deliverables and tests complete

> Proceed to Phase 14 only after all completion criteria are satisfied.
