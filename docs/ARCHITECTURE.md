# Proposed architecture

Status: **Proposed, with scoped owner-approved review resolutions**, 2026-12-02; see [decision record](implementation/REVIEW.md). These documentation approvals do not authorize implementation. Source: [requirements](REQUIREMENTS.md). No implementation exists. [Risks](RISKS.md) identifies approval gates and [research](RESEARCH.md) separates documented behavior from untested compatibility.

## Intent and alternatives

Produce useful application schemas and synthetic relational data without exporting client records. Prefer a small modular solution with a provider-neutral engine and explicit SQL Server capabilities. No cross-engine translation, general plugin system or distributed infrastructure.

| Approach | Benefit | Cost / decision |
|---|---|---|
| SMO scripting + catalog queries + ScriptDom | Object-level control, native definitions, explicit phased deployment and exclusions | Recommended subject to task 003; inventory reconciliation and scripting coverage need real tests |
| DacFx-led extraction/deployment | Established declarative schema tooling and cross-platform SqlPackage | Considered; deployment planning and security exclusions require careful auditing; package licensing must be checked separately from repository MIT |
| Custom metadata queries and handwritten DDL | Minimal framework dependencies | Reject as default: reproducing modules/indexes/types becomes a large SQL scripting project |

Do not adopt SMO and DacFx simultaneously by default. If task 003 disproves SMO suitability, replace ADR-002 and revise affected tasks before proceeding.

## Projects and dependency direction

| Project | Responsibilities | References |
|---|---|---|
| `src/SyntheticDb.Core` | Immutable schema/config/plan/diagnostic models, provider/output contracts | BCL only initially |
| `src/SyntheticDb.Engine` | Artifact I/O, inference, rule binding, seeds, dependency/count planning, streaming generation | Core; approved expression/locale libraries |
| `src/SyntheticDb.SqlServer` | Catalog extraction, native scripting, SQL analysis, aggregate queries, SQL planning/deployment, validation | Core, SqlClient, SMO, ScriptDom, Dapper |
| `src/SyntheticDb.Cli` | Argument binding, safe credential input, explicit operation orchestration, local presentation | Core, Engine, SqlServer, System.CommandLine, DI/logging, NLog |
| `tests/SyntheticDb.Tests` | Unit/property/architecture tests, artifact/SQL fixtures | Production projects as needed |
| `tests/SyntheticDb.IntegrationTests` | Disposable real SQL Server behavior, permission and privacy fixtures | SqlServer, Engine, Testcontainers |
| `tests/SyntheticDb.CliTests` | Process-level workflows, scripts, package smoke tests | Built CLI and isolated SQL fixtures |

Avoid separate projects for each responsibility. Use feature folders and one type per file. CLI composes services; reusable operations remain callable without CLI. Engine never references SqlClient/SMO/ScriptDom, source credentials or a concrete provider. Provider-neutral contracts may carry opaque provider metadata; only SqlServer interprets it. Internals remain internal; publish Core, Engine and SqlServer libraries and a CLI tool, with XML documentation and compatibility tests for public contracts.

```mermaid
flowchart LR
  S[Authorized source] --> E[Metadata extraction]
  S --> P[Read-only aggregate profiling]
  E --> A[Independent confidential artifacts]
  P --> A
  A --> R[Review and edit rules]
  R --> V[Offline preflight and SQL security analysis]
  V --> D[Online destination authorization]
  D --> G[Sequential deterministic generation]
  G --> B[Create-only SQL Server output]
  G --> Q[Segmented SQL Server scripts]
  B --> F[Validation before commit]
  Q --> X[Guarded external execution and validation]
```

## Extraction and native schema

Metadata discovery uses database-scoped VIEW DEFINITION plus CONNECT, with an inventory completeness check and no queries of application rows. Application SELECT is not required; an otherwise read-only source account with authorized SELECT is allowed for both build stages, while extraction remains metadata-only. Source/destination accounts stay separate. Missing definitions, permissions or unsupported required objects block completeness. SMO must use schema-only scripting; source row data, current identity last-values, sequence current-values and database statistics are not schema payloads. Native definitions can contain confidential literals. Analyze before publishing a usable bundle: detected embedded credentials block publication and yield only redacted findings; never silently rewrite definitions. Other confidential metadata/literals can remain in raw exports and require private review. Unknown secrets remain a residual static-analysis risk. The first table-only extraction slice blocks modules/defaults/computed executable definitions until this guard exists.

Persist `schema.json` and `schema.sql`. The structured model includes relationships, ordered key tuples, native type details, collation and capabilities. The SQL artifact contains object definitions with stable object markers; extraction creates metadata linking each object to an exact byte range/hash and deployment phase in `schema.json`. Provider code parses and verifies these ranges before deployment. Never execute the monolithic native file indiscriminately. Reject SQLCMD commands and unexpected batches. The engine sees constraints/capabilities, not a universal SQL AST.

Inventory every user object. Security exclusions must include a dependency-closure check: an excluded principal or external endpoint needed by a module makes that application schema unsupported until the owner supplies an authorized revised source artifact. Excluding an object must never masquerade as a complete application reproduction.

## Deterministic generation

Preflight resolves a frozen plan containing schema/config/profile fingerprints, generator version, explicit counts, per-table seeds, key domains, relationship selections, expression order, native deployment phases and resource budgets. No source access after export.

Derive each table seed as SHA-256 over a length-prefixed UTF-8 tuple `(SyntheticDb.Seed.v1, globalSeedInvariantDecimal, schemaName, tableName)`; names retain exact case. Use the first 64 bits in big-endian order as input to a pinned PRNG algorithm with checked-in reference vectors (task 011). Do not use GetHashCode or global Faker state. Order tables/columns/keys by persisted identifiers using ordinal ordering while resolving identifier equality and uniqueness under database collation. One random stream per table; no row/column streams in v1. Generation batch sizes do not affect logical iteration or PRNG consumption.

Preallocate generated integer/GUID/encoded key domains from row ordinals. Use decimal arithmetic or BigInteger for SQL decimal(38,s) domains; CLR decimal alone cannot represent the full range. Foreign keys reference complete tuples, including alternate keys. Unique key domains use injective mappings with finite capacity checks; arbitrary explicit/string/collation-sensitive domains use bounded buffers plus a disk-backed sorted spill index under an explicit storage quota. Task 026 must prove this strategy; never substitute an unbounded HashSet or arbitrary retries. Scratch contains only generated data and remains confidential; delete current-run scratch on disposal, report leftovers after crashes, and never treat it as resumable state.

Seed/config/schema/generator and dependency versions, locale dataset, fixed reference clock, ordering, relationship populations and execution semantics define reproducibility. Logical supplied values are reproducible; rowversion, physical layout, temporal transaction timestamps and explicitly allowed database-generated nondeterminism are reported outside that guarantee. Changes to parent populations may change children. Deterministic GUIDs are not time-based Guid.CreateVersion7().

## Planning relationships and expressions

Build dependency graphs and strongly connected components. Acyclic components use topological order. Cyclic components preallocate complete key tuples and insert while internal FKs have not yet been created; then add `WITH CHECK` FKs and verify trust before commit. UNIQUE/PK constraints remain enforced. No general deferrable-constraint assumption. Handle self-reference, disjoint/overlapping cycles, multiple edges, shared PK/FK columns and composite partially-null FKs according to SQL Server semantics. Impossible row counts or shared domains fail preflight.

Explicit records count toward the table total, validate as ordinary records and do not mix with generated rows in Explicit mode. Excluded tables remain empty; never silently expand selection. Proportional counts use floor(sourceCount * percentage / 100) with exact decimal input, checked Int64 results and no automatic parent-count adjustment. Full scale uses an available authorized exact count. Suppressed/missing counts require Fixed or an explicit per-table count.

NCalc is the proposed parser candidate. Inspect its AST and bind to project-owned scalar operations; never pass configuration directly to an unrestricted evaluator. Reject unknown nodes/functions and member access. No object parameters, delegates, async functions, lambda compilation, reflection, plugins or environment access. Use explicit typed semantics in CONTRACTS. Expressions form an intra-row DAG; SQL constraints remain separate and are never evaluated as C# code. Supported CHECK forms are normalized to a documented subset; other checks need approved explicit satisfying values plus a supported validation path, or execution blocks. Do not promise a general SQL constraint solver.

## Destination execution and transactions

Offline validation precedes connections and creation. Online checks verify an operator-authorized environment policy, certificate validation, server identity, database identity and source provenance. Aliases, availability groups, restored/cloned databases and inadequate identity visibility require fail-closed handling; connection string inequality is insufficient. External isolation supplies the trust anchor; application self-reported server names alone cannot authenticate an environment.

Use CREATE DATABASE in autocommit and treat its success as the name reservation; if another execution won the race, refuse without adopting its database. Record an execution marker in the newly created database and retain a live connection. Provision a restrictive deployment principal; administrative authority is only used for creation and required database settings. All supported DDL, generated rows, deferred relationships and final validation run under one explicit SqlTransaction where SQL Server permits it. Nontransactional settings occur before it and are reported as retained infrastructure on failure. No distributed transaction.

Bulk copy consumes a streaming DbDataReader adapter, with an explicit external transaction, KeepIdentity, KeepNulls and appropriate CheckConstraints. Never UseInternalTransaction (it would commit per batch). Preserve schema identity start/increment, not production current counter; reseed/sequence restart past generated allocations using synthetic values only. Never infer rollback of sequence state. Abort rather than exhaust a configured log/storage budget; warn that estimates cannot guarantee database space consumption. Rollback can outlast the cancellation deadline and must be reported accurately.

Final validation compares intended schema/object inventory, counts, constraints/trust, orphan relationships, unique/check behavior, computed/default/identity/sequence settings and trigger state before committing. Post-commit verification is separately reported: if its connection is lost, report Indeterminate rather than Success or an unproven rollback. Fresh-connection confirmation of the committed completion marker distinguishes known completion from unknown outcome.

The database state machine is Absent -> CreatedIncomplete -> Populating -> Validating -> Completed. Failure rolls back what can be rolled back and leaves CreatedIncomplete; process death/ambiguous commit becomes Unknown until inspected. Existing databases are never adopted, retried into or dropped. Retained incomplete databases need manual operator cleanup outside v1.

## Triggers, computed values and outputs

Do not suppress triggers silently. Approved load-safe triggers fire using ordinary parameterized insertion when bulk batch semantics would change results; forbid data-generating or data-mutating triggers unless their behavior has an explicit supported plan, row-count policy and deterministic boundary. A trigger requiring external access blocks. Schema-preserve-only triggers may be created after loading only when an explicit reviewed classification establishes that loading does not require their effects. Generic inference is insufficient; task 031 establishes the bounded policy.

Computed columns are omitted from insert buffers; schema-verified deterministic computed expressions can be used only when dependencies are supported. Keys depending on unknown server-computed values require a tested mapping strategy or block. Temporal tables are an investigation gate, not silently supported; task 032 must resolve current/history/period behavior with an explicit support decision. Unsupported required features fail before creation.

Both outputs consume the same frozen plan and row stream. The direct sink owns database/transaction sessions; SQL scripts write UTF-8 incrementally and segment at deterministic boundaries. A root script executed only through the documented, tested sqlcmd invocation in [CONTRACTS](CONTRACTS.md) guards server/database identity, creates the database and executes ordered segments within one session/transaction; `:On Error exit` and fail-fast execution are required. The invocation disables variable substitution and unsafe commands/startup behavior, enforces validated TLS and fails on SQL errors. Serialization must also prevent SQLCMD command/batch injection and preserve literal substitution tokens. SSMS/arbitrary clients are outside v1. Generated segments are not standalone append scripts. Direct execution never interprets arbitrary SQLCMD input. Publish no success manifest until output files are complete; external script execution must validate the database itself. External editing can invalidate every guarantee.

## Diagnostics and performance

Use OperationResult plus immutable diagnostics for expected failures; exceptions remain internal and are sanitized at boundaries. CLR union types are optional where outcomes are genuinely exclusive; the JSON format uses stable explicit discriminators independent of compiler syntax. ILogger abstractions are local; NLog is CLI-only and redaction occurs before formatting.

Sequential streaming bounds RAM by batch bytes, maximum row size, fixed caches and graph/config size, not by total row count. Limits apply to LOBs, expressions, artifacts, diagnostics, scratch disk and scripts. Reject over-budget plans. Measure 10k/1m/10m synthetic rows and skewed/composite relationships; record peak managed heap, process memory, spill volume, throughput, cancellation acknowledgement and SQL log growth. No benchmark or throughput guarantee exists yet.
