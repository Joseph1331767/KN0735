# Vault Compiler (KN0735)

> LLM-Powered Obsidian Vault Compiler — Transform any content into a structured, interlinked Obsidian vault.

## Overview

This project ingests files (documents, PDFs, code, images, etc.), converts them to Markdown with stable line-addressable IDs, and uses LLM reasoning to discover concepts and relationships. The final output is an Obsidian-compatible vault with wiki-links, hover summaries, and audit logs.

**Key Principles:**
- LLMs plan; deterministic code applies edits
- Every line has a stable ID (`^L######`) that never drifts
- User notes are never directly rewritten by LLMs

## Tech Stack

| Component | Choice |
|-----------|--------|
| Language | TypeScript |
| Bundler | Vite |
| Backend | Node.js (port 3221) |
| Frontend | Vite dev server (port 3222) |
| Distribution | npm package |

## Project Structure

```
KN0735/
├── .agent/                      # Agent workflows
│   └── workflows/               # Slash command definitions
├── agent_user_bin/              # Agent + User collaboration space
│   └── phased_development/      # Development phase plans
│       ├── phase_overview.md    # High-level phase map
│       └── phase_NN.md          # Individual phase specifications (00-19)
├── ai_user_bin/                 # User-provided inputs
│   └── deep-research-report.md  # Original specification
└── src/                         # Source code (to be created)
```

## Development Phases

This project follows a 20-phase development plan:

| Phase | Name | Description |
|-------|------|-------------|
| 00 | Foundation | Project scaffolding, core types |
| 01 | Ingestion | File reading, zip extraction |
| 02 | Conversion | Format conversion, line-ID assignment |
| 03 | Vault Builder | Folder structure, frontmatter |
| 04 | LLM Provider | Provider abstraction, prompts |
| 05-11 | LLM Stages | 6-stage analysis and linking pipeline |
| 12 | Audit | Logging and error handling |
| 13 | Library | Public API packaging |
| 14-16 | UI | Upload, browser, context menus |
| 17 | Edge Cases | Stability hardening |
| 18 | Integration | E2E testing |
| 19 | CLI + npm | Final deployment |

See `ai_user_bin/phased_development/` for detailed phase plans.

## Quick Start (After Implementation)

```bash
# Install globally
npm install -g vault-compiler

# Initialize a vault
vault-compiler init --vault "./my-vault"

# Start the server
vault-compiler serve
# Backend: http://localhost:3221
# Frontend: http://localhost:3222
```

## Security

- All file operations are restricted to the configured vault folder
- API keys stored in user's home directory (`~/.vault-compiler/keys.json`)
- No secrets are ever written to the vault

## License

[To be determined]

## Contributing

See phase documentation in `agent_user_bin/phased_development/` for development workflow.
