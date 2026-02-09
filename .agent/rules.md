# Cmprsn Project Rules

### Phased Development Core Rules
- **Phase Sequence**: You MUST follow the phases in `agent_user_bin/phased_development/` sequentially. Do not skip phases or begin work on Phase N+1 until Phase N is verified and locked.
- **Syncing**: Every time the agent resumes work, it should consider running `/phase` to ensure the internal `task.md` and `task_boundary` are accurately reflecting the active phase.
- **Gap & Gate Priority**: Items in "Gap Checklists" and "Phase Gates" are HIGHER priority than raw deliverables. If a Gate is unverified, the phase is not complete.
- **Traceability**: All technical decisions must align with the `visualizer_info_abstraction.md` and the specific constraints defined in the active phase file.
- **No Manual Testing**: As per global user rules, the agent will not use the browser tool for testing; instructions for manual verification must be clearly handed off to the user.
