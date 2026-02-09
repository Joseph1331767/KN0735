# vault_compiler_phase_19_cli_npm.md

> Package the complete system as an npm-installable CLI tool with quick setup and secure vault targeting.

---

## 19.1 Purpose

This final phase packages everything into a user-friendly npm package. Users can install globally, initialize a vault with a simple command, and run the server. The CLI enforces security by restricting file operations to the configured vault folder.

---

## 19.2 Scope (IN / OUT)

### IN
- CLI entry point (`vault-compiler` command)
- `init` command: creates `.vault-compiler.json` in vault folder
- `serve` command: starts backend (3221) + frontend (3222)
- `build` command: runs full pipeline without server
- npm package configuration
- Path traversal security enforcement
- API key storage in user home directory
- README with quick start guide

### OUT
- **Complete, deployable system**

---

## 19.3 Deliverables

- [ ] [D19-01] Create `/bin/cli.ts`
  - [ ] Parse CLI arguments (yargs or commander)
  - [ ] `init`, `serve`, `build` commands
- [ ] [D19-02] Create `/bin/commands/init.ts`
  - [ ] Create `.vault-compiler.json` in vault folder
  - [ ] Prompt for LLM API key (store in home dir)
- [ ] [D19-03] Create `/bin/commands/serve.ts`
  - [ ] Start Express backend on port 3221
  - [ ] Start Vite frontend on port 3222
  - [ ] Open browser automatically
- [ ] [D19-04] Create `/bin/commands/build.ts`
  - [ ] Run full compile pipeline
  - [ ] Output to configured vault
- [ ] [D19-05] Create `/src/security/path-guard.ts`
  - [ ] Validate all paths are within vault root
  - [ ] Reject path traversal attempts
- [ ] [D19-06] Create `/src/security/key-storage.ts`
  - [ ] Store API keys in `~/.vault-compiler/keys.json`
  - [ ] Never in vault folder
- [ ] [D19-07] Update `package.json`
  - [ ] `bin` field for CLI
  - [ ] `files` field for npm publish
  - [ ] Scripts: `start`, `build`, `test`
- [ ] [D19-08] Create `README.md`
  - [ ] Quick start guide
  - [ ] Command reference
  - [ ] Configuration options
- [ ] [D19-09] Write CLI tests

---

## 19.4 Implementation Details

### 19.4.1 CLI Commands

```bash
# Install globally
npm install -g vault-compiler

# Initialize a vault
vault-compiler init --vault "C:/Users/You/MyVault"

# Start the server
vault-compiler serve
# Backend: http://localhost:3221
# Frontend: http://localhost:3222

# Run compile without server
vault-compiler build
```

### 19.4.2 Vault Config File

`.vault-compiler.json` in vault root:

```json
{
  "vaultName": "My Knowledge Vault",
  "createdAt": "2026-02-08T20:00:00Z",
  "options": {
    "linkDensity": "medium",
    "enableOCR": false
  }
}
```

### 19.4.3 Key Storage Location

```
~/.vault-compiler/
└── keys.json
    {
      "openai": "sk-...",
      "anthropic": "sk-ant-..."
    }
```

### 19.4.4 Path Guard Implementation

```typescript
function validatePath(requestedPath: string, vaultRoot: string): boolean {
  const resolved = path.resolve(requestedPath);
  const vaultResolved = path.resolve(vaultRoot);
  return resolved.startsWith(vaultResolved + path.sep);
}
```

---

## 19.5 Isolation Requirements

- **Inputs required**: All previous phases complete
- **Outputs produced**: Production-ready npm package
- **System is complete after this phase**

---

## 19.6 Gap Checklist

- [ ] Can users install with a single npm command?
- [ ] Does `init` create valid config?
- [ ] Does `serve` start both servers?
- [ ] Is path traversal prevented?
- [ ] Are API keys secure?

---

## 19.7 Gate Checklist

- [ ] `npm install -g vault-compiler` works
- [ ] `vault-compiler init` creates config
- [ ] `vault-compiler serve` starts servers on correct ports
- [ ] `vault-compiler build` produces valid vault
- [ ] Path security prevents directory escape
- [ ] API keys never appear in vault

---

## 19.8 Verification Tests

### Unit Tests
- [ ] `path-guard.test.ts`: Path traversal prevention
- [ ] `key-storage.test.ts`: Key read/write

### CLI Tests
- [ ] `cli.test.ts`: Init command
- [ ] `cli.test.ts`: Serve command (quick start/stop)
- [ ] `cli.test.ts`: Build command

### Manual Verification
- [ ] Fresh install on clean system
- [ ] Full workflow: init → serve → upload → browse
- [ ] Verify vault opens correctly in Obsidian

---

## 19.9 Test Results

| Test ID | Status | Notes |
|---------|--------|-------|
| Path guard | ⬜ Pending | |
| Key storage | ⬜ Pending | |
| CLI init | ⬜ Pending | |
| CLI serve | ⬜ Pending | |
| CLI build | ⬜ Pending | |
| Fresh install | ⬜ Pending | |
| Full workflow | ⬜ Pending | |
| Obsidian open | ⬜ Pending | |

---

## 19.10 Completion Criteria

This phase is DONE when all of the following are true:

- [ ] All deliverables marked `[x]`
- [ ] All gap checklist items answered affirmatively
- [ ] All gate checklist items passing
- [ ] All verification tests passing
- [ ] Test results table updated with outcomes
- [ ] README is complete and accurate
- [ ] Package publishes to npm successfully (or is ready to publish)

---

## 🎉 System Complete

After Phase 19, the LLM-Powered Obsidian Vault Compiler is:

- ✅ **Installable** via `npm install -g vault-compiler`
- ✅ **Secure** with vault folder restriction
- ✅ **Functional** with all 6 LLM stages
- ✅ **Usable** through web UI or CLI
- ✅ **Tested** with comprehensive test coverage
- ✅ **Documented** with README and audit logs

**Ready for production use!**
