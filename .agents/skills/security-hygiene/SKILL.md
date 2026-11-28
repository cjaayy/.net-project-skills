---
name: security-hygiene
description: Prevent credential leaks, SQL injection, XSS, CSRF, path traversal, and unauthorized endpoints. Use when configuring authentication, MySQL connections, file uploads, Razor forms, or HTTP headers.
---

# Security Hygiene

## Checklist
1. **Zero Hardcoded Secrets:** Load all MySQL connection strings, API keys, and signing secrets from `dotnet user-secrets`, environment variables, or gitignored `appsettings.Development.json`. Never commit credentials.
2. **Protect Forms & File Uploads:** Enforce anti-forgery tokens on all state-changing `POST` handlers, apply rate limiting on auth/public endpoints, validate file extension, MIME/signature, and size limits, and save uploads under generated GUID filenames to prevent path traversal.
3. **Prevent SQL Injection, XSS & Open Redirects:** Use parameterized SQL or EF Core LINQ exclusively (never string interpolation in raw SQL). Rely on Razor's automatic HTML encoding, avoid `@Html.Raw(...)` on untrusted data, and validate redirects with `Url.IsLocalUrl(...)`.
4. **Verify Auth on Every Mutation:** Require `[Authorize]` and verify user identity and record ownership server-side inside every `OnPost*`, `PUT`, `PATCH`, and `DELETE` handler.
