---
name: phase-planner
description: Break complex features or refactors into small, sequential, verifiable phases before writing code. Use when building new modules, multi-file features, or system migrations.
---

# Phase Planner

## Workflow
1. **Map Scope First:** List the exact Razor Pages, PageModels, models/services, and MySQL tables affected before editing anything.
2. **Split Into Sequential Phases:** Group changes into small, testable milestones (e.g., Phase 1: MySQL Schema & Models, Phase 2: Data Access & PageModel Handlers, Phase 3: Razor View Integration).
3. **Complete Before Advancing:** Finish and verify the current phase cleanly before moving to the next phase.
4. **Keep Context Light:** Focus only on files relevant to the active phase.
