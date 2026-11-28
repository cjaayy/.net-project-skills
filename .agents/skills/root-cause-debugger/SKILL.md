---
name: root-cause-debugger
description: Diagnose and fix bugs at their exact root cause without guesswork or band-aid patches. Use when troubleshooting runtime errors, failed builds, broken UI states, Razor binding issues, or MySQL query failures.
---

# Root-Cause Debugger

## Diagnostic Steps
1. **Reproduce & Isolate:** Identify the exact request, Razor form payload, user state, or local MySQL condition triggering the failure.
2. **Trace Data Flow:** Follow the execution path from the `.cshtml` form/event through PageModel binding (`[BindProperty]`, `ModelState`) and service logic down to the MySQL query or connection configuration.
3. **Fix the Source:** Patch the underlying defect directly. Do not mask errors with empty `try/catch` blocks, silent null coalescing, or arbitrary retries.
4. **Verify Side Effects:** Confirm the fix resolves the issue without breaking adjacent pages, handlers, or database constraints.
