# Proposed artifact, API and CLI contracts

Status: Proposed implementation targets with owner-approved review resolutions recorded in [REVIEW](implementation/REVIEW.md). These are not working commands or implementation authorization. Requirements are authoritative in [REQUIREMENTS](REQUIREMENTS.md); task-level changes must update these contracts before their consumers are implemented.

## Artifact contracts

Each JSON root carries `artifactType`, `formatVersion` (initially `1.0`), `provider` (`sqlserver`), `producerVersion`, and `schemaFingerprint`. Unknown major versions, unknown required members/capabilities, duplicate JSON properties and invalid values fail. Permit only documented additive optional fields in a supported minor version. Paths are explicit, not an implicit workspace.

| Artifact | Payload and binding |
|---|---|
| `schema.json` | Complete supported object inventory; logical/native types; lengths in bytes and characters; precision/scale; collation; keys/constraints/relationships; extraction security exclusions; source identity digest; engine version; native object ranges/phases and native SHA-256 |
| `schema.sql` | Schema-only definitions in canonical UTF-8, CRLF, no BOM; never source rows, physical production paths, connection credentials, current identity/sequence counters or SQLCMD directives. Detected embedded credential literals block bundle publication rather than being rewritten; other confidential metadata/literals can remain and require review |
| `profile.json` | Policy version/hash, exclusions, coverage/status per metric, acquisition time, schema fingerprint, suppression reasons and permitted aggregate values; absent/suppressed/permission-denied/timed-out are distinct from zero |
| `generation.json` | Seed, reference date, locale, volume defaults/overrides, table selection, column rules, explicit records and source artifact hashes; no connection strings |
| `extraction-report.json` | Object inventory reconciliation, unsupported/excluded counts and diagnostic references; no raw definitions |
| `security-report.json` | Stable code, object locator, rule id, blocking status, location and remediation; never offending literal text |
| `preflight-report.json` | Fingerprints, resolved counts, support/security results, deployment phases, offline/online checks and dry-run status; no executable permission token |
| `generation-report.json` | Execution id, phase/status, intended/actual counts, versions/hashes, durations, throughput, final validation, rollback and retained-database state; no row values |

Fingerprint: SHA-256 over canonical structured schema content excluding volatile timestamps, fingerprint fields and reports, plus exact native file hash. Canonical property order is ordinal, object inventories sort by stable qualified identifiers, numeric text is invariant, and array order remains semantic for composite keys and explicit records. Profile/config bind to the resulting schema fingerprint; preflight binds every consumed artifact hash to prevent stale reports. Hashes detect accidental changes, not authenticity. Reanalyze native bytes immediately before deployment; do not accept a previous report as authorization. Stage outputs in same-directory temporary files with restrictive permissions and rename only after complete; multi-file bundles become usable only after schema.json is finalized with all hashes. Do not overwrite existing output files unless an explicit artifact-only overwrite option is approved; never confuse that with database replacement.

Proposed default resource limits: JSON input 64 MiB, SQL definitions 256 MiB, nesting 64, individual generated variable value 1 MiB, batch 8 MiB or 1,000 rows (whichever first), in-memory key index 32 MiB, scratch quota 10 GiB. Exceeding these adjustable finite limits blocks rather than truncates data. Final measured defaults are reviewed in task 037; limits are not performance guarantees.

## Library interfaces

Each method returns `Task<OperationResult<T>>` for I/O or `OperationResult<T>` for pure planning and accepts CancellationToken when work is interruptible. Expected errors carry diagnostic codes, not raw SqlException. Names follow the existing no-Async-suffix convention. Request/result records live beside their owning feature; task specs define their exact fields before implementing consumers.

| Owner | Signature / responsibility |
|---|---|
| Core | `ISchemaExtractor.Extract(ExtractionRequest, CancellationToken)` -> `Task<OperationResult<SchemaBundle>>` |
| Core | `IStatisticalProfiler.Profile(ProfileRequest, CancellationToken)` -> `Task<OperationResult<ProfileArtifact>>` |
| Engine | `ConfigurationProposer.Propose(SchemaModel, ProfileArtifact?, ProposalOptions)` -> `OperationResult<GenerationConfiguration>` |
| Engine | `GenerationPlanner.Plan(PlanningRequest, CancellationToken)` -> `Task<OperationResult<GenerationPlan>>` |
| Core | `IGenerationOutput.Execute(GenerationPlan, IAsyncEnumerable<TableRow>, CancellationToken)` -> `Task<OperationResult<GenerationReport>>` |
| Core | `IDatabaseValidator.Validate(ValidationRequest, CancellationToken)` -> `Task<OperationResult<ValidationReport>>` |
| Engine | `RecordGenerator.Generate(GenerationPlan, CancellationToken)` -> `IAsyncEnumerable<TableRow>` |

Provider capabilities specify supported native features, type ranges, identifier comparison, deployment phases and validation needs. They never claim universality or instantiate empty future providers. `TableRow` contains stable table id, ordinal and typed scalar cells; it carries only synthetic/explicit data. The sink is sequential and consumes rows in plan order. Direct output can request deterministic key domains through the plan but cannot reach source records. Destination authorization is online, scoped to an execution, not serializable as a reusable trust token. Core generator extension contracts accept typed scalar context and a per-table random source; v1 registration is explicit trusted composition, no assembly discovery.

Task005 establishes the ProfileArtifact model before offline consumers: schema/policy fingerprints and table metrics containing a state (Available/Suppressed/Excluded/PermissionDenied/TimedOut/Unavailable) and nullable Int64 row count. A value is present only for Available. Tasks008/013 may use synthetic profile fixtures against this model; actual profile reading/schema/policy/query enforcement lands in018/019. Task008 initially supports no-profile configuration only; enabling profile file input waits for018/019 validation.

## Generation configuration

Initial shape:

```json
{
  "artifactType": "generation",
  "formatVersion": "1.0",
  "provider": "sqlserver",
  "producerVersion": "0.1.0",
  "schemaFingerprint": "<sha256>",
  "seed": 42,
  "referenceDate": "2026-01-01T00:00:00Z",
  "locale": "en",
  "volume": { "mode": "Fixed", "count": 100 },
  "tables": {
    "dbo.OrderStatuses": {
      "mode": "Explicit",
      "records": [{ "Id": 1, "Name": "Pending" }]
    },
    "dbo.Orders": {
      "selected": true,
      "count": 100,
      "columns": {
        "TotalAmount": { "expression": "Round(Quantity * UnitPrice, 2)" }
      }
    }
  }
}
```

Table maps are a convenience for ordinary names; canonical identities are separate schema/name fields in schema.json. Resolve qualified config names with a proper quoted-identifier parser; ambiguous dotted names fail and can use a documented table-id form. Explicit config overrides heuristics but never security/types/constraints. Heuristics record confidence and reasons; unresolved columns block instead of receiving silently invalid defaults. Proposals default to all tables selected; selecting none is valid schema-only generation. Developer-approved explicit values remain potentially confidential.

## Expression language

Scalar literals, case-sensitive column identifiers (bracket escaping for unusual names), parentheses, `+ - * / %`, comparisons, `&& || !`, `?:`, and `??`. Functions: `Round`, `Abs`, `Min`, `Max`, `AddDays`, `AddMonths`, `Concat`, `Substring`, `Length`, `Coalesce`, `ToInt64`, `ToDecimal`, `ToString`, `ParseDate`. No implicit culture-dependent conversions. Proposed Round mode is midpoint-to-even; date functions use UTC DateTimeOffset and checked ranges. Null arithmetic propagates null, comparisons with null except equality fail binding unless handled explicitly, and conditional/coalesce/logical operations short-circuit. SQL three-valued constraint semantics are separate. Numeric overflow, division by zero and invalid conversions are diagnostic failures, never coerced defaults. SQL decimal(38,s) semantics use a bounded arbitrary precision representation; float keys/checks need a supported exact strategy or block.

Maximum expression length 4,096 characters, AST depth 32, 256 AST nodes, 1,024 evaluation steps and 65,536 output characters per evaluation; finite plan-wide parsed-expression cache. Validate before evaluation, use a typed allowlist interpreter with no host object access, and check cancellation between bounded evaluations. Task 022 must verify NCalc grammar/AST suitability, including the exact `?:`/`??` syntax, or propose a reviewed alternate library; do not implement a custom parser without a new ADR. No executable schema expressions enter this evaluator.

## CLI

Required paths are explicit; stderr is progress/human diagnostics, stdout is a concise stable JSON operation result under `--json` or human summary otherwise. `--report <path>` writes the full report. No secrets in stdout/stderr. All commands support `--help`, appropriate cancellation and noninteractive failure behavior.

| Command | Inputs and behavior |
|---|---|
| `extract` | `--source-connection-stdin --schema-out --native-out --report`; metadata only, never profiles implicitly |
| `profile` | `--schema --source-connection-stdin --profile-policy --profile-out --report`; aggregates only |
| `configure` | `--schema [--profile] --config-out`; proposes rules without source connection |
| `validate` | `--schema --native --config [--profile] --report`; offline preflight by default; `--online --destination-connection-stdin --destination-policy` adds nonmutating target checks |
| `generate` | Same artifacts, `--output database|sql`, destination policy, output-specific paths; generates with mandatory preflight; database output requires destination connection; `--dry-run` never creates/writes a database |
| `build` | Convenience extract/profile/configure pipeline using one `--source-connection-stdin` read-only account with metadata visibility and authorized SELECT; profiling **enabled by default**, `--no-profile` explicitly disables it; no automatic deployment before the developer reviews generation.json |
| `inspect-database` | Destination-only read-only validation of an owned completed/incomplete database; never regeneration or mutation |

`profile` and `build` do not silently continue after denied/timed-out enabled profiling: report failure and require an explicit --no-profile rerun or policy exclusions. No source credentials are accepted by offline configure/validate/generate. Safe noninteractive input is one connection string through redirected stdin; for the convenience pipeline only the source is live. The owner permits one read-only source account for both build stages: extraction uses metadata queries only even when that account has authorized SELECT. Standalone extract must succeed without application SELECT; SELECT alone does not justify rejecting an otherwise read-only account. All source modes still reject write/EXECUTE/ownership/impersonation/control capabilities. Source and destination credentials remain separate. Destination generation runs separately. Interactive input can use a no-echo prompt. Never accept password-bearing connection strings in arguments by default; do not implement a vault. Credentials must be injected by a human-controlled process outside AI access. --dry-run can write its requested report; it does not read source rows or reserve a database. Script dry-run resolves rows/counts/bytes estimates without producing the deployment payload.

Exit codes: 0 success; 2 usage/config/artifact error; 3 unsupported feature or generation infeasibility; 4 security/authorization refusal; 5 connection/permission/timeout failure; 6 execution or final validation failure with confirmed rollback; 7 rollback or commit outcome unknown/incomplete; 130 cancelled with known outcome. If cancellation leaves an unknown outcome, 7 takes precedence. Diagnostic codes are stable (`SDB-ART-*`, `SDB-SEC-*`, `SDB-PLAN-*`, `SDB-SQL-*`, `SDB-RUN-*`). No configurable severity policy, `--force`, `--resume`, replacement or append command.

## SQL script runner

Owner-approved v1 execution surface: a documented, tested `sqlcmd` runner only. SSMS and arbitrary script clients are outside the v1 execution contract. Task 030 records the supported sqlcmd variant/version per client platform and exact invocation before claiming script support; an unavailable runner is a blocker, not permission to install one.

The invocation must disable scripting-variable substitution (`-x`), disable unsafe commands/startup/environment behavior (`-X1`), fail with a nonzero process exit on SQL errors (`-b`), and require encryption and certificate validation with the chosen version's documented options. The generated root also uses `:On Error exit`, target/create-only guards and one population transaction. Only generator-owned include/error-control directives and batch separators are permitted. Target names and include paths must not depend on SQLCMD variables or untrusted directive text. Validate every emitted file at the SQLCMD processing boundary as well as the T-SQL boundary.

SQL quoting alone is insufficient. Encode data and identifiers so embedded line breaks cannot introduce SQLCMD commands or batch separators; preserve literal `$(NAME)` text without substitution. Reject an unrepresentable required native definition before publishing output, rather than rewriting business logic or weakening runner controls. Task 030 must prove exact direct/script parity for substitution tokens, multiline values, hostile identifiers and command-like text, plus refusal of unsafe payload directives. External modification or a different invocation invalidates the tested guarantees.

## Destination authorization policy

An explicitly supplied local policy binds the authenticated SQL Server endpoint to an operator-controlled environment identifier, accepted certificate identity, expected server/instance identities, permitted engine versions, permitted new database name pattern, and denied source database provenance. It contains no passwords. Task 009 must establish how identity is corroborated in isolated environments and fail if insufficient; hashes of names are not proof. SQL output embeds the same reviewed identity guard and expected new database name in its root runner. The policy is an authorization input, not an override for findings.
