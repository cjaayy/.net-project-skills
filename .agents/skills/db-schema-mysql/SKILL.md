---
name: db-schema-mysql
description: Enforce clean MySQL database schema design, fast parameterized query patterns, and strict server-side access control. Use when creating MySQL tables, writing EF Core or SQL migrations, optimizing queries, or enforcing ownership and role checks.
---

# MySQL Schema & Access Control

## Rules
1. **Explicit Relations, Engine & Indexes:** Use `InnoDB` and `utf8mb4` (`utf8mb4_unicode_ci`). Define explicit primary/foreign keys, `NOT NULL` constraints, appropriate column lengths (`VARCHAR`), and indexes on columns used in `WHERE`, `JOIN`, and `ORDER BY` clauses.
2. **Lean, Parameterized Queries:** Never use `SELECT *` in production paths and never concatenate user input into SQL. Fetch only required columns via explicit projections (`.Select(...)` or named SQL columns), use `AsNoTracking()` for read-only EF Core queries, and avoid N+1 query loops.
3. **Least-Privilege Server-Side Access:** Because MySQL does not enforce application-level RLS automatically, scope every query and mutation on the server by the authenticated user's ID and role (`WHERE id = @Id AND user_id = @UserId` or explicit policy checks) so users can only read or modify authorized records.
4. **Safe Localhost Migrations:** Make schema changes additive and reversible whenever possible via EF Core migrations (`dotnet ef migrations`) or versioned SQL scripts, and keep local seed data idempotent.
