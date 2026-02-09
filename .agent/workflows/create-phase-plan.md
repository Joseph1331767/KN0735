---
description: Create a comprehensive phased development plan from user requirements.
---

# Create Phase Plan Workflow

Use this workflow to transform user requirements into a structured, multi-phase development plan. This workflow produces a `phase_overview.md` and individual `phase_NN.md` files in the `agent_user_bin/phased_development/` directory.

---

## Section 1: Initial Context Gathering

Before generating any phases, you must fully understand the user's intent.

### 1.1 Clarify the Objective
- Ask the user to describe the **end goal** of the project or feature set.
- If the user's description is vague, probe with clarifying questions:
  - "What is the core problem this solves?"
  - "What are the must-have features vs. nice-to-haves?"
  - "Are there any existing constraints (tech stack, dependencies, timelines)?"

### 1.2 Capture All Requirements
- Create a temporary scratchpad (mental or in notes) listing:
  - **Functional requirements** (what the system must do)
  - **Non-functional requirements** (performance, security, extensibility)
  - **User-provided constraints** (existing code, tools, patterns)
  - **Implicit requirements** (things the user expects but didn't state explicitly)

### 1.3 Identify Dependencies
- Note any external systems, APIs, or prior phases that must exist before this work begins.
- Flag if foundational work exists or needs to be created.

---

## Section 2: Draft the Phase List (First Pass)

Generate a high-level phase list with abstracts before detailed planning.

### 2.1 Create Phase Overview Draft
Write a draft `phase_overview.md` containing:

```markdown
# [Project Name] — Development Phase Checklist (Abstracts + Purposes)

> This is the **high-level phase map** only (no deep task lists yet).
> Next step: individual `.md` per phase with full tasks, gates, and verification.

---

## Phase 00 — [Phase Title]
**Purpose:** [One-sentence goal of this phase]
- [Key activity 1]
- [Key activity 2]
- [Key activity 3]

**Key outputs:**
- [Deliverable 1]
- [Deliverable 2]

---

## Phase 01 — [Phase Title]
...
```

### 2.2 Phase Abstraction Guidelines
For each phase abstract, include:
- **Purpose**: A single sentence explaining *why* this phase exists.
- **Key activities**: 2-4 bullets describing *what* happens in this phase.
- **Key outputs**: Concrete deliverables produced by this phase.

### 2.3 Ordering Principles
- **Dependencies flow downward**: Phase N should not depend on Phase N+1.
- **Foundations first**: Infrastructure, types, and core interfaces precede features.
- **Isolated increments**: Each phase should produce testable, demonstrable value on its own.
- **Avoid circular coupling**: If Phase 03 needs Phase 05, restructure the order.

---

## Section 3: Refinement Pass (Second Pass)

Before creating individual phases, perform a comprehensive review of the phase list.

### 3.1 Coverage Audit
Verify that the phase list captures:
- [ ] All explicit user requirements
- [ ] All implicit requirements (error handling, edge cases, logging, etc.)
- [ ] All user-stated "nice-to-haves" (marked as optional if appropriate)
- [ ] Integration points between phases
- [ ] Human-in-the-loop verification moments (if needed)

### 3.2 Gap Detection
Ask yourself:
- "If I execute all phases in order, will the system fully meet the user's original intent?"
- "Are there foreseeable edge cases or failure modes not addressed?"
- "Does each phase have a clear 'done' state?"

### 3.3 Isolation Audit
For each phase, verify:
- [ ] It can be implemented without forward references to later phases.
- [ ] It produces outputs that later phases can consume without ambiguity.
- [ ] It has a clear verification strategy that doesn't require later phases.

### 3.4 User Review Checkpoint
Present the refined phase list to the user with:
- Summary of overall scope
- Any flagged risks or ambiguities
- Questions about prioritization (if "optional" phases exist)

Wait for user approval before proceeding to individual phase creation.

---

## Section 4: Create Individual Phase Files

Once the phase list is approved, create each `phase_NN.md` file sequentially.

### 4.1 Phase File Location
All phase files go in: `agent_user_bin/phased_development/`
- Naming: `phase_00.md`, `phase_01.md`, ..., `phase_NN.md`
- Sub-phases (if needed): `phase_05.1.md`, `phase_05.2.md`, etc.

### 4.2 Phase File Template

Use this template for each phase file:

```markdown
# [project]_phase_NN_[snake_case_title].md

> [One-paragraph summary of what this phase achieves and why it matters.]

---

## NN.1 Purpose

[Explain the problem this phase solves and why the system needs this to exist. 
Include rationale for architectural decisions if applicable.]

---

## NN.2 Scope (IN / OUT)

### IN
- [Feature or component explicitly included]
- [Another included item]

### OUT
- [Explicitly excluded item] — [brief reason or future phase reference]
- [Another excluded item]

---

## NN.3 Deliverables

High-detail task list. Each deliverable should be atomic and verifiable.

- [ ] [DNN-01] [Deliverable title]
  - [ ] [Sub-task if needed]
  - [ ] [Sub-task if needed]
- [ ] [DNN-02] [Deliverable title]
- [ ] [DNN-03] [Deliverable title]

> Mark items as `[x]` when completed, `[~]` when partially done.

---

## NN.4 Implementation Details

### NN.4.1 [Component/Subsystem Name]
[Detailed specification of how to implement this component.
Include data structures, interfaces, file paths, and behavioral contracts.]

### NN.4.2 [Another Component]
[Continue as needed for each major deliverable or system piece.]

---

## NN.5 Isolation Requirements

This phase is designed to be self-contained:
- **Inputs required**: [What must exist before this phase starts]
- **Outputs produced**: [What this phase creates for downstream phases]
- **No forward dependencies**: [Confirm this phase doesn't require future phases]

---

## NN.6 Gap Checklist

Before proceeding to the next phase, answer explicitly:

- [ ] [Question 1: Does X work correctly?]
- [ ] [Question 2: Can Y be done without manual intervention?]
- [ ] [Question 3: Are all edge cases handled?]
- [ ] [Question 4: Is the output consumable by downstream phases?]

> All gaps must be checked and answered affirmatively before phase completion.

---

## NN.7 Gate Checklist

Hard requirements that MUST pass before this phase is considered complete:

- [ ] [Gate 1: Critical invariant or test that must pass]
- [ ] [Gate 2: Another non-negotiable requirement]
- [ ] [Gate 3: Schema/contract validation]

> Gates are non-negotiable. If a gate fails, the phase is not complete.

---

## NN.8 Verification Tests

### Unit Tests
- [ ] [Test 1: Description]
- [ ] [Test 2: Description]

### Integration Tests
- [ ] [Test 1: Description]
- [ ] [Test 2: Description]

### Manual Verification (if applicable)
- [ ] [Step 1: What the human must observe or confirm]
- [ ] [Step 2: Another human checkpoint]

> All tests must reside in `/src/tests/` with naming: `phase_NN.test.ts`

---

## NN.9 Test Results

Record actual test outcomes here during execution:

| Test ID | Status | Notes |
|---------|--------|-------|
| [Test 1] | ⬜ Pending | |
| [Test 2] | ⬜ Pending | |

> Status legend: ✅ Pass, ❌ Fail, ⬜ Pending, ⚠️ Partial

---

## NN.10 Completion Criteria

This phase is DONE when all of the following are true:

- [ ] All deliverables marked `[x]`
- [ ] All gap checklist items answered affirmatively
- [ ] All gate checklist items passing
- [ ] All verification tests passing
- [ ] Test results table updated with outcomes

> Proceed to Phase [NN+1] only after all completion criteria are satisfied.
```

---

## Section 5: Quality Checks

### 5.1 Per-Phase Validation
After creating each phase file, verify:
- [ ] Deliverables are atomic (one clear action each)
- [ ] Tasks are ordered by dependency (earlier tasks enable later ones)
- [ ] Gap/Gate questions are answerable with "yes/no" or pass/fail
- [ ] Verification tests are concrete (not vague like "ensure it works")
- [ ] No orphaned references to undefined injections, schemas, or handlers

### 5.2 Cross-Phase Validation
After all phases are created, verify:
- [ ] No circular dependencies between phases
- [ ] No undefined forward references
- [ ] phase_overview.md accurately reflects all created phases
- [ ] Numbering is sequential and consistent

---

## Section 6: Edge Case Handling

### 6.1 Large or Ambiguous Phases
If a phase feels too large:
- Split it into sub-phases (e.g., `phase_05.1.md`, `phase_05.2.md`)
- Each sub-phase should still follow the full template
- Update `phase_overview.md` to reflect sub-phases

### 6.2 Optional or Deferred Phases
If a phase is optional or may be skipped:
- Mark it clearly in the overview: `## Phase NN (Optional) — [Title]`
- Include in the phase file: `> This phase is optional and may be deferred.`
- Document what happens if this phase is skipped

### 6.3 Phases Requiring User Input Mid-Execution
If a phase requires human decisions during implementation:
- Add a dedicated subsection: `## NN.X User Decision Points`
- List each decision point with context and options
- Instruct the agent to pause and use `notify_user` at these points

### 6.4 Phases with External Dependencies
If a phase depends on external factors (APIs, third-party tools):
- Add a subsection: `## NN.X External Dependencies`
- List each dependency with fallback strategies
- Include in gates: "External service X is accessible and responding"

---

## Section 7: Finalization

### 7.1 Update Phase Overview
After all phases are created, update `phase_overview.md`:
- Ensure all phases are listed in order
- Verify abstracts match the detailed phase files
- Add a "Next Step" section pointing to Phase 00

### 7.2 Commit the Plan
Once all files are created:
- Notify the user that the phase plan is complete
- Provide paths to all created files
- Summarize total phase count and estimated scope

### 7.3 Handoff to Execution Workflow
Direct the user to use `/phase` workflow to begin execution:
- "Use `/phase` to synchronize and begin executing Phase 00."

---

## Quick Reference: Directory Structure

```
agent_user_bin/
└── phased_development/
    ├── phase_overview.md      # High-level map of all phases
    ├── phase_00.md            # Foundation phase
    ├── phase_01.md            # First feature phase
    ├── phase_02.md            # ...
    ├── phase_NN.md            # Final phase
    └── phase_NN.X.md          # Sub-phases if needed
```

---

## Quick Reference: Checklist Nomenclature

| Symbol | Meaning |
|--------|---------|
| `[ ]`  | Uncompleted / Pending |
| `[x]`  | Completed |
| `[~]`  | Partially complete / In progress |
| `[/]`  | In progress (alternate notation) |

---

## Quick Reference: Common Phase Titles

For consistency, use descriptive titles following this pattern:
- `Phase 00 — Foundation + [Core Setup Area]`
- `Phase NN — [Feature/System Name] + [Action/Goal]`

Examples:
- `Phase 00 — Foundation + Deterministic Harness`
- `Phase 01 — TreeStore: Spines, Tiers, Chins, Spans`
- `Phase 05 — Handler Runtime + Registry JSON + Output Verification`
- `Phase 11 — Tooling + Dev UX (CLI + Visualizer + Minimal Test UI)`
