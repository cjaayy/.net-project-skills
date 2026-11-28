---
name: fast-iteration
description: Keep code edits surgical, targeted, and fast during active development. Use when modifying existing files, debugging errors, or implementing step-by-step tasks.
---

# Fast Surgical Iteration

## Workflow
1. **Targeted Edits Only:** Modify only the specific methods, Razor markup blocks, or handlers needed for the current task. Do not reformat or rewrite unrelated parts of a `.cshtml` or `.cs` file.
2. **Fix Root Causes:** Trace errors to their actual source (model binding mismatch, MySQL query shape, DI lifetime, connection config) instead of applying defensive band-aids.
3. **Lightweight Verification:** During rapid iteration, skip slow full-solution rebuilds or heavy static analysis runs unless explicitly requested. Verify changes directly via targeted checks or concise diffs.
