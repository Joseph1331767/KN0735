---
description: Synchronize and execute the Phased Development loop.
---

# Phased Development Workflow

Use this workflow to reliably move through technical phases while ensuring no architectural drift occurs.

### 1. Context & Repository Discovery
- Search for the phases directory: `agent_user_bin/phased_development/`.
- If this is a fresh session or context is low, read `phase_overview.md` to re-align on the total project map.

### 2. Identify the "Active Phase"
- Scan phase files in sequential order (`phase_00.md`, `phase_01.md`, etc.).
- The **Active Phase** is the first file in the sequence that:
    - Has uncompleted tasks (Deliverables).
    - Has unverified Gates or Gap Checklists.
    - Has failed verification tests.

### 3. Synchronize Internal Tracking
- Read the **Active Phase** file.
- Update `task.md` (the internal agent tracker) to match the Deliverables and Gates of that phase.
- **Update Phase Document**: Explicitly mark off checkboxes in the `phase_nn.md` document:
    - Use `[x]` for completed items.
    - Use `[~]` for semi-complete or partially implemented items.
- Use `task_boundary` to set the project state to that phase.

### 4. The Implementation Loop
- **Verify Gaps/Gates**: Before coding, check if any "Gap" or "Gate" items from the phase file indicate a breakdown in requirements or earlier foundations.
- **Communication**: If you need user input, information, or need to ask a question, append your questions in the discussion thread.
- **Micro-Tasking**: Break the phase's deliverables into small, comfortable workloads.
- **Implement**: Execute the code changes for one or more deliverables.

### 5. Verification & Handoff
- **Automated Verification**: Run the tests specified in the phase file.
- **Test Integrity**:
    - All automated tests MUST reside in `/src/tests/`.
    - Tests for a specific phase MUST follow the naming scheme `phase_NN.test.ts` (e.g., `phase_06.test.ts`).
    - Ensure these tests are completed, passing, and visible in the repository before marking a phase as complete.
- **Manual Handoff**: 
    - If the phase requires human verification (e.g., "Human user must check UI layout"), use `notify_user` to provide a concise bulleted list of focus points.
    - **Wait** for user confirmation before marking the gate as passed.

### 6. Progression
- Only move to the next phase file when the current phase's **Completion Criteria** are fully satisfied and all **Gates** are locked.
