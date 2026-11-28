---
name: api-contract-validator
description: Enforce strict input validation, predictable response shapes, and clean error handling on Razor Page handlers, Minimal APIs, and controllers. Use when creating or updating endpoints, Razor forms, or AJAX handlers.
---

# API & Razor Handler Contract Validator

## Rules
1. **Validate at the Boundary:** Bind explicit InputModels/DTOs with DataAnnotations (or FluentValidation), check `ModelState.IsValid` before running business logic, and never bind raw EF entities directly to `[BindProperty]`.
2. **Consistent Responses & Status Codes:** Follow the Post-Redirect-Get (PRG) pattern on Razor Page mutations with clear validation feedback, and return uniform JSON/ProblemDetails shapes with accurate HTTP status codes (`200`, `201`, `400`, `401`, `403`, `404`, `409`, `500`) on JSON/API handlers.
3. **Safe Error Messages:** Return actionable, user-safe validation and error messages without exposing internal stack traces, `MySqlException` details, connection strings, or environment info.
4. **Idempotency & Guardrails:** Enforce anti-forgery tokens on `POST` handlers, guard against duplicate form submissions or unique-key conflicts cleanly, and reject oversized or malformed payloads/uploads early.
