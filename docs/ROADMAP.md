# Roadmap

Status: Proposed. Every implementation task is Not Started. The dependency-aware [plan](implementation/PLAN.md) is authoritative for task ordering; this document defines scope horizons.

| Milestone | Outcome / review checkpoint |
|---|---|
| M0 Foundation and feasibility | SDK/dependency evidence, minimal tested solution, safe I/O and artifact contracts |
| M1 First safe vertical slice | Metadata export -> reviewed fixed configuration -> preflight -> one-table new database -> validation; source disconnected |
| M2 Deterministic relational generation | Scalar domains, explicit/selected counts, keys, acyclic and cyclic tuples |
| M3 Privacy-first profile-informed workflow | Restricted source aggregate release and profile-guided proposals |
| M4 Declarative constrained generation | Reviewed expression evaluator, CHECK/computed/default behavior, bounded key spill |
| M5 Application-ready native schema and scripts | Modules/indexes/identity/sequences/triggers, explicit advanced-feature gates, guarded SQL output |
| M6 Validation and resilience | Independent validation, rollback/cancellation, public CLI workflows, attack/property/resource/platform evidence |
| M7 Distribution readiness | Local quality pipeline/CI, versioned public API, package installation tests and release documentation; no publication |

Before broadening a slice, show its concrete end-to-end result and unmet limitations. A milestone does not waive remaining mandatory v1 requirements. Do not advertise v1 until all acceptance gates pass.

Future capabilities, explicitly outside v1:

- PostgreSQL/MySQL, Azure SQL deployment models, additional SQL Server versions and cross-engine evolution.
- Custom C# execution, dynamic plugin loading/discovery/package management, standardized public reference datasets.
- Comprehensive profiling and multiple configurable privacy levels.
- Managed workspaces, manifests, portable archives and import/export.
- Selective business-schema/column extraction, automatic schema sanitization and configurable validation severities.
- Controlled replacement, regeneration, incremental append/update, runtime checkpoints and resumable generation.
- Parallel tables/records, producer-consumer pipelines, backpressure and throttling, row/column independent random streams.
- Vaults/dedicated credential resolution and enterprise secret integration.
- AI assistance, MCP, desktop/web interfaces, hosted services.
- CSV/JSON/other-engine outputs, distributed tracing/external monitoring.
- Mandatory advanced mutation/signing/performance regression gates, self-contained executables and container distribution.

Existing extension seams are provider capabilities, typed generator registration, independent operation APIs and output contracts. Add implementation only when a concrete future requirement justifies it. Resume would require a new transactional/reproducibility design; parallelism would require a versioned random-stream contract; additional providers must expose differences rather than emulate SQL Server implicitly.
