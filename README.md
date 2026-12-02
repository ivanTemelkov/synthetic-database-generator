# SyntheticDb

SyntheticDb is a planned, domain-independent .NET library and CLI for reproducing SQL Server application schemas and generating synthetic development data without copying client records.

**Status: planning only. No application, commands, packages, or platform support have been implemented or validated.** The planning package remains under owner review, with four scoped resolutions accepted in the [decision record](docs/implementation/REVIEW.md). Those documentation decisions do not authorize implementation or publication.

The intended audience is developers and coding agents working with authorized, reviewed artifacts. Version 1 targets SQL Server 2022/2025, Windows/Linux/macOS clients, reusable NuGet libraries, and a .NET global/local tool. Schema extraction and restricted aggregate profiling run separately; subsequent generation works without source access. Outputs are a newly created SQL Server database or SQL Server deployment scripts requiring a documented, tested sqlcmd runner. SSMS/arbitrary script clients are outside the v1 execution contract. “Portable” means portable between supported SQL Server environments, not between database engines.

Security starts with read-only source access, separate destination credentials, create-only destinations, local processing, strict preflight checks, and confidential artifacts. Aggregates and schema definitions can still disclose confidential information. There is no telemetry, AI service, UI, MCP server, or automatic upload.

Read these documents in order:

1. [Requirements and scope](docs/REQUIREMENTS.md).
2. [Architecture](docs/ARCHITECTURE.md), [contracts](docs/CONTRACTS.md), and [support matrices](docs/SUPPORT-MATRIX.md).
3. [Security](docs/SECURITY.md), [risks and owner decisions](docs/RISKS.md), and [technical research](docs/RESEARCH.md).
4. [Implementation plan](docs/implementation/PLAN.md), [task status](docs/implementation/PROGRESS.md), and [roadmap](docs/ROADMAP.md).
5. [Agent workflow](AGENTS.md), [coding conventions](CODING-STYLE.md), and [ADRs](docs/adr/ADR-001.md).

The existing MIT [LICENSE](LICENSE) is preserved. The original idea describes licensing as undecided; owner confirmation is required before distribution. No database artifacts, secrets, or client material belong in this repository.
