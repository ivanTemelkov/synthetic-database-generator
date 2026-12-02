# SyntheticDb agent instructions

## Purpose and authority

Build generic schema extraction and reproducible synthetic generation libraries with a thin CLI. The current repository is a planning baseline. **Do not implement until the owner approves the planning package and authorizes a task or named sequence.** Architecture proposals remain Proposed until approval is recorded. Requirements from `docs/REQUIREMENTS.md` govern scope; `docs/RISKS.md` records unresolved decisions. Never silently weaken them.

Before code changes, restate the goal and assumptions in 3–5 lines, identify affected files, risks and trade-offs, and challenge unnecessary complexity. Ask 1–3 focused questions only when a material decision is unresolved. Prefer small, reviewable changes; explain major edits and report non-trivial results.

Read `CODING-STYLE.md`. The owner-approved platform baseline is C#, net11.0, SDK 11.0.100 and explicitly pinned C# 15; nullable, warnings as errors and Runtime Async remain required. ADR-001 records that approval and the remaining deterministic synthetic-GUID exception and license decisions. Do not install missing software, change system configuration, download tools, or bypass missing permissions autonomously. Stop and request the needed assistance.

## Project-local .NET skills

Portable skills from [dotnet/skills](https://github.com/dotnet/skills) are installed
in `.agents/skills/<skill-name>/SKILL.md`, including supporting references and
scripts, for these eight upstream plugin groups:

- `dotnet`
- `dotnet11`
- `dotnet-advanced`
- `dotnet-data`
- `dotnet-test`
- `dotnet-msbuild`
- `dotnet-nuget`
- `dotnet-diag`

This project-local skill installation does not register native plugins, enable
MCP servers, install LSP services, or load host-specific custom agents or hooks.

Before relevant .NET work, inspect installed skill descriptions and read the
narrowest applicable `SKILL.md`; load supporting references only as needed.
`csharp-expert` provides routing guidance when the specialist is unclear. A
reference to an uninstalled specialist or tool does not authorize installing it.

These skills supplement this file, `CODING-STYLE.md`, requirements and approved
ADRs. Preserve the net11.0 / SDK 11.0.100 / C# 15 baseline, Dapper data access,
xUnit/property-test plans, local naming and deterministic synthetic-GUID policy.
EF Core, MSTest and other out-of-scope examples do not change project choices.

Skill instructions do not authorize implementation, software/tool downloads,
SDK setup, system configuration changes, external services, telemetry, uploads,
source-data access or execution of bundled scripts. Obtain the authorization
required by existing project rules before those actions. The v1 product
exclusion of plugins/MCP remains in force; these are development guidance only.

`.agents/dotnet-skills.json` records the pinned upstream revision and complete
plugin-to-skill inventory. `.agents/dotnet-skills-LICENSE.txt` preserves the
upstream MIT license. Update skills only on explicit owner request, reviewing
upstream changes and preserving UTF-8 / CRLF repository conventions.

## Security boundaries

- Use synthetic fixtures only. Never connect to production or use client data to develop/test.
- Source credentials and processes remain outside AI-accessible environments. Never request or inspect production connection strings.
- Source access is metadata-only extraction or separately authorized read-only aggregation. Do not copy reference rows, samples, raw extrema, categories, or keys.
- Keep generation independent of source connections. No AI SDKs, outbound telemetry, automatic uploads, or credential persistence.
- Reject existing destinations. Never add replacement, force, append, drop, automatic deletion, or resume behavior.
- Security scanning, artifact validation and destination authorization precede deployment; defaults fail closed.
- Quote SQL identifiers through provider code; parameterize values. Sanitize database exceptions before any logging/reporting. Never log raw SQL bodies, literals, credentials, source records, or connection strings.
- Treat schema, profile, explicit data and diagnostics as confidential until reviewed. Never automatically add them to Git.
- Do not execute arbitrary code from expressions, configuration, SQLCMD directives, plugins, or assemblies.

## Task workflow

1. Read README, requirements, architecture, security, contracts, support matrix and applicable ADRs.
2. Read `docs/implementation/PROGRESS.md`; select an owner-authorized eligible task.
3. Read its complete `TASK-xxx.md`, verify dependencies are Completed with evidence, and check decisions listed in its Dependencies section.
4. Implement only its scope. Stop for missing tools, permissions, infrastructure or unresolved architectural gates; record the blocker and affected requirements rather than inventing a workaround.
5. Use Red–Green–Refactor. Expected failure must demonstrate the missing behavior, not a broken environment. Use property tests for invariants and real isolated SQL Server tests for SQL semantics.
6. Run the focused checks first, then the required task and milestone gates. Quality commands must work locally without relying on a CI vendor.
7. Verify acceptance criteria. Update related docs and PROGRESS with command, result, environment, dates, limitations and decisions.
8. Report changed files, decisions, checks, remaining risks and recommended next task. Do not automatically start unrelated tasks, commit, publish, or install software.

## Quality and scope

Use Windows CRLF line endings and UTF-8 for repository text files, as enforced by `.editorconfig` and `.gitattributes`. Preserve this rule when creating or editing planning documents, source, configuration and generated SQL artifacts.

Follow dependency directions; async only for I/O; cancellation tokens; constructor DI; immutable public data; structured `ILogger` diagnostics; no hidden global random state. Preserve local naming (no Async suffix), Allman braces and explicit comparers. Dapper is the default for catalog queries; SqlClient bulk copy/transaction APIs are justified provider-specific exceptions. NLog is a local CLI provider, never a core dependency. A UUID generated as synthetic data must follow the deterministic policy rather than use current-time UUIDv7.

Every task must leave the existing solution buildable and testable. Gates include Release build, nullable/analyzer warnings as errors, formatting, focused unit/property tests, applicable SQL 2022/2025 integration and CLI tests, architecture rules, vulnerability audit, secret scanning and packaging validation as those facilities land. Never report skipped infrastructure tests as passed. Research-only task 001 leaves the initial no-solution repository unchanged except evidence/docs.

No UI, MCP, hosted service, AI integration, other database providers, plugins, broad profiling, archives/workspaces, parallel generation, checkpoint/resume, mutation testing requirement, signing requirement, or self-contained/container distribution in v1. Docker is permitted for authorized disposable test infrastructure only.

PROGRESS tracks development, not runtime checkpoints. Set Completed only after required checks pass. Planning documentation creation does not complete implementation tasks.
