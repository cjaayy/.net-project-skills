# dotnet-razor-project-skills

Reusable AI coding agent skills (`.agents/skills`) tailored for **ASP.NET Core (.NET) Razor Pages, C#, Minimalist CSS, and local MySQL (`localhost`)** projects.

---

## Included Skills

| Skill | Purpose |
| :--- | :--- |
| `api-contract-validator` | Strict input validation, predictable response shapes, anti-forgery checks, and clean error handling on Razor Page handlers and API endpoints. |
| `db-schema-mysql` | Clean MySQL (`InnoDB` / `utf8mb4`) schema design, indexed parameterized queries, lean projections, and strict server-side access control. |
| `fast-iteration` | Surgical, targeted, minimal-diff code edits during active development and debugging. |
| `git-ship-clean` | Atomic commits, diff inspection, conventional commit prefixes, and secret scanning before pushing. |
| `lean-architecture` | Lean ASP.NET Core Razor architecture, normalized local MySQL schemas, thin PageModels, and zero unnecessary boilerplate. |
| `minimalist-ui` | Monochrome grey minimalist UI rules, bare Iconoir icons, maroon-red destructive buttons, and responsive layouts. |
| `phase-planner` | Break complex features and refactors into small, sequential, verifiable phases before writing code. |
| `ponytail` | Lazy senior dev mode (`lite`, `full`, `ultra`) — smallest change that solves the task with concise replies. |
| `project-conventions` | .NET Razor + MySQL (`localhost`) stack conventions, folder structure, naming rules, and local file storage patterns. |
| `root-cause-debugger` | Diagnose and fix bugs at their exact root cause without guesswork or band-aid patches. |
| `security-hygiene` | Prevent credential leaks, SQL injection, XSS, CSRF, path traversal, unsafe uploads, and unauthorized mutations. |

---

## Folder Structure

```text
your-dotnet-razor-project/
└── .agents/
    └── skills/
        ├── api-contract-validator/SKILL.md
        ├── db-schema-mysql/SKILL.md
        ├── fast-iteration/SKILL.md
        ├── git-ship-clean/SKILL.md
        ├── lean-architecture/SKILL.md
        ├── minimalist-ui/SKILL.md
        ├── phase-planner/SKILL.md
        ├── ponytail/
        │   ├── SKILL.md
        │   └── references/
        ├── project-conventions/SKILL.md
        ├── root-cause-debugger/SKILL.md
        └── security-hygiene/SKILL.md
```

---

## How to Copy into Your Project

### Option 1: Copy All Skills into an Existing .NET Razor Project

#### Windows (PowerShell)
Run from the root of your target .NET Razor project:

```powershell
New-Item -ItemType Directory -Force -Path .agents\skills | Out-Null
Copy-Item -Path "path\to\dotnet-razor-project-skills\.agents\skills\*" -Destination .agents\skills\ -Recurse -Force
```

#### macOS / Linux / Git Bash
Run from the root of your target .NET Razor project:

```bash
mkdir -p .agents/skills
cp -R path/to/dotnet-razor-project-skills/.agents/skills/* .agents/skills/
```

### Option 2: Copy Only Specific Skills

Copy individual skill folders from `.agents/skills/<skill-name>` into your project's `.agents/skills/` directory:

```bash
mkdir -p .agents/skills
cp -R path/to/dotnet-razor-project-skills/.agents/skills/minimalist-ui .agents/skills/
cp -R path/to/dotnet-razor-project-skills/.agents/skills/ponytail .agents/skills/
```

---

## How to Use

1. **Automatic Activation:** Open your ASP.NET Core Razor project in an AI IDE/agent that supports `.agents/skills` (such as **Google Antigravity**, Cursor, Windsurf, or Claude Code). The agent reads each `SKILL.md` frontmatter description and automatically applies matching skills based on your prompt.
2. **Explicit Prompting:** Reference any skill directly in chat when you want strict adherence:
   - `"Use phase-planner to break down the authentication module."`
   - `"Build the settings Razor Page following minimalist-ui and api-contract-validator."`
   - `"ponytail ultra — fix the null user claim bug in OnPostAsync."`
   - `"Use db-schema-mysql to write the MySQL schema and queries for orders."`
3. **Customize Stack Rules:** Edit `.agents/skills/project-conventions/SKILL.md` if you want to adjust EF Core vs. Dapper/MySqlConnector usage, CSS framework choices, or folder conventions for a new repository.
