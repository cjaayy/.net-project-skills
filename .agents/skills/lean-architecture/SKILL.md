---
name: lean-architecture
description: Design lean, maintainable ASP.NET Core Razor backends, local MySQL schemas, and lightweight service layers. Use when designing database tables, Razor Page handlers, auth flows, or local hosting setups.
---

# Lean Architecture & Resource Efficiency

## Principles
1. **Flat, Normalized MySQL Schemas:** Keep MySQL tables straightforward with clear foreign keys and indexes. Avoid premature sharding, complex message brokers, unnecessary generic repository/Unit-of-Work wrappers over EF Core, or unneeded caching layers.
2. **Localhost & Resource Friendly:** Optimize SQL queries, connection pooling, payload sizes, and local disk retention so the app runs fast and reliably on local Kestrel + MySQL (`localhost`).
3. **Thin PageModels & Endpoints:** Keep Razor `PageModel` handlers and Minimal API endpoints thin — validate input at the boundary, execute the query or mutation cleanly, and return consistent results or redirects.
4. **Security by Default:** Never hardcode MySQL passwords or signing secrets, always enforce `[Authorize]` and ownership checks on mutations, and parameterize/sanitize all external inputs.
