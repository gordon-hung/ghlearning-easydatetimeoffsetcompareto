# AGENTS.md

Instructions for AI coding agents (Codex, Claude Code, GitHub Copilot, Cursor and similar tools) working in **ghlearning-easydatetimeoffsetcompareto**.

## Read the README first

Before changing anything, read the project documentation:

- [README.md](README.md) - English
- [README.zh-TW.md](README.zh-TW.md) - Traditional Chinese (繁體中文)

The README explains what this sample demonstrates, how it is organised and how to run it. Treat it as the source of truth for the intent of the project.

**Keep both README files in sync.** When a change affects behaviour, configuration, setup steps or project structure described in the README, update `README.md` and `README.zh-TW.md` in the same change.

## Repository facts

- GitHub: `gordon-hung/ghlearning-easydatetimeoffsetcompareto`

## Conventions

- Follow the existing code style and `.editorconfig` (when present). Match the surrounding code before introducing new patterns.
- Values in `appsettings*.json` are local development samples. Never commit real secrets, tokens or connection strings.
- Commit messages follow Conventional Commits (`feat:`, `fix:`, `refactor:`, `docs:`, `chore:`, `ci:`).

## Running the sample

There is no project or solution file. `src/Program.cs` is a single-file program run with the .NET 11 SDK:

```bash
dotnet run src/Program.cs
```

Each `Compare(...)` call prints the actual `CompareTo` result next to the expected one; keep the expected values correct when you change the sample times. Keep the explanations in `README.md` and `README.zh-TW.md` in step with the code.
