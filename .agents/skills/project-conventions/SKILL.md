---
name: project-conventions
description: Enforce the ASP.NET Core (.NET) Razor Pages + MySQL (localhost) tech stack, folder structure, naming rules, and local file storage patterns. Use whenever scaffolding features, writing MySQL queries, handling file uploads, or creating Razor views and PageModels.
---

# .NET Razor & MySQL (Localhost) Project Conventions

## 1. Locked Tech Stack & Local Environment
- **Framework:** ASP.NET Core (.NET) Razor Pages with C#
- **Styling & Icons:** Clean CSS / Tailwind CSS + **Iconoir** (`iconoir` CSS / official Iconoir assets, strictly follow the `minimalist-ui` skill)
- **Database:** MySQL on `localhost` (`127.0.0.1:3306` / `localhost:3306`, `InnoDB`, `utf8mb4`), via EF Core (`Pomelo.EntityFrameworkCore.MySql`) or `MySqlConnector` + Dapper
- **Auth & Sessions:** ASP.NET Core Cookie Authentication / ASP.NET Core Identity backed by MySQL
- **Media & File Storage:** Local disk storage (`wwwroot/uploads/` for public assets or a dedicated local folder outside `wwwroot` served through authorized handlers for private files)
- **Runtime:** Local Kestrel (`dotnet run` / `dotnet watch`)

## 2. Local MySQL & Storage Architecture
- **Connection Strings on Localhost:** Keep the MySQL connection string (`Server=localhost;Port=3306;Database=...;User=...;Password=...;`) in `dotnet user-secrets` or gitignored `appsettings.Development.json`. Never hardcode credentials in `Program.cs` or committed `appsettings.json`.
- **No Large Blobs in MySQL:** Never store images, videos, or binary files as `BLOB`/`LONGBLOB` columns in MySQL. Write files to local disk using safe GUID filenames and store only metadata (stored key/relative path, original filename, MIME type, file size, owner ID) in MySQL.
- **Atomic Cleanup:** Whenever a record or file is deleted, remove both the file on disk and its metadata row in MySQL cleanly.
- **Lean Queries:** Select only explicit columns in EF Core (`.Select(...)` with `AsNoTracking()` for reads) or SQL queries (avoid `SELECT *`) and always use parameterized queries.

## 3. Folder & Naming Conventions
- `Pages/` - Razor Pages (`Index.cshtml` + `Index.cshtml.cs`), layouts (`Shared/_Layout.cshtml`), and partials (`_PartialName.cshtml`) using `PascalCase`.
- `Models/` - Database entities, InputModels, ViewModels, and DTOs using `PascalCase.cs`.
- `Data/` - `AppDbContext.cs`, MySQL connection helpers, and EF/SQL migrations using `PascalCase.cs`.
- `Services/` - Focused business logic and local file storage helpers using `PascalCase.cs`.
- `wwwroot/` - Static files (`css/`, `js/`, `lib/`, `uploads/`) using `kebab-case`.

## 4. Security & Environment Guardrails
- Enforce `[Authorize]` and explicit server-side user/role ownership checks on every protected Razor Page, handler, and mutation.
- Keep ASP.NET Core Anti-Forgery validation enabled on all `POST` handlers.
- Never commit real MySQL passwords, cookie/JWT signing keys, or local `.env` / `appsettings.Development.json` secrets to Git.
