# Proposed security architecture and threat model

Status: Proposed, with owner-approved source-account and sqlcmd-runner resolutions recorded in [REVIEW](implementation/REVIEW.md); no controls implemented. See [requirements](REQUIREMENTS.md), [risks](RISKS.md), [contracts](CONTRACTS.md) and [SQL support boundaries](SUPPORT-MATRIX.md).

## Assets and trust boundaries

Assets: confidential source records, source/destination credentials, executable schema definitions, profile statistics, developer explicit values, destination databases, local scratch/artifacts and trustworthy reports. Adversaries include malicious artifacts/configurations, accidental operators, compromised dependencies and observers combining multiple aggregate exports. The source and supplied schema are untrusted inputs even when the operator is authorized.

```mermaid
flowchart TD
  H[Human-controlled credential process] --> S[Read-only source client]
  S --> A[Confidential local schema and aggregate artifacts]
  A --> R[Human artifact review boundary]
  R --> E[Offline generation engine]
  E --> O[Authorized isolated destination / script output]
  A -. explicit reviewed sharing only .-> AI[External coding agent]
```

Source credentials and production connections must stay outside AI-accessible workspaces and processes. A human runs extraction/profiling in a separate authorized environment and reviews outputs before an agent receives them. Application code cannot enforce that a privileged host, debugger, shell history or AI process never reads a secret.

## Threats and controls

| Threat / surface | Application-enforced control | Operational control / residual risk | Tests |
|---|---|---|---|
| Production write or source as target | Distinct connection roles and identities; create-only policy; no source write commands; destination policy; privilege verification/refusal | Dedicated source login has no write/EXECUTE privileges; isolated dev instance with no production route. A writable view or compromised server defeats superficial intent flags | 004,009,036 |
| Existing database/race adoption | Creation is reservation; inspect authentic identity; refuse create collision; execution marker scoped to current run | Never use dbcreator/sysadmin against shared production. Marker is not deletion authorization | 009,034 |
| Record leakage via profiler | Provider-owned aggregate queries only; parameterized predicates, identifiers quoted; no samples/strings/categories/keys/extrema selected; suppress in SQL before transfer | Authorized aggregate principal still can see source values server-side; query plan/SQL errors can disclose; host controls matter | 018–020,036 |
| Inference from small counts | Minimum k=20 proposed, SQL-side suppression of totals/distinct/null/cardinality, fixed non-source-derived buckets, merge/suppress complementary cells | Not differential privacy; repeated exports/overlapping scopes and outside knowledge can disclose. Artifacts stay confidential; review every release | 018–020,036 |
| Schema literals/secrets/remote execution | ScriptDom parse, deny dangerous AST nodes, object dependency closure, fail on unresolved dynamic SQL/encrypted definitions; scan literals without echo | Static analysis cannot prove arbitrary SQL harmless. Human reviews raw schema privately; destination network egress denied | 007,028,036 |
| SQL injection | Values parameterized; identifiers validated/quoted with provider rules; script literals typed; no SQLCMD input execution in direct sink | Attacker-controlled stored procedures and triggers need semantic/security review beyond quoting | 007,030,036 |
| Credential/log leakage | stdin/no-echo input, no persistence, redaction before ILogger/reports, sanitized SqlException code mapping; no raw message fallback | stdin/passwords exist in process memory; prevent dumps, tracing and inherited environments; never feed production secrets to agents | 004,036 |
| Artifact tampering / stale preflight | Version/JSON Schema validation, exact hashes, bind native bytes and regenerate preflight, resource budgets; refuse unknown required capabilities | Hashes are not signatures. An attacker replacing all artifacts can recompute them; trusted review and ACLs still required | 005,007,036 |
| Expression escape / denial of service | Typed scalar AST allowlist, no member/host access, finite syntax/evaluation/output limits, no arbitrary handlers/plugins | A library parser bug remains possible; pin/audit and fuzz inputs; never claim evaluator sandboxing by default | 022–024,036 |
| Resource exhaustion | Finite row/batch/AST/file/cache/scratch budgets, query timeouts, cancellation; single transaction resource checks | SQL log rollback/locking can be expensive; operators reserve disk and monitor. Full-scale capability has no size guarantee | 026,034,037 |
| Dependency compromise | Minimal direct dependencies, exact central versions, lock graph, auditing, notices and release review | Audits miss unknown vulnerabilities; no claim of vulnerability-free packages | 001,039,041 |
| Script misuse / client-side injection | Tested sqlcmd-only invocation disables variable substitution and unsafe command/startup behavior; command-safe serialization; guarded single session, target checks/create-only, XACT_ABORT/TRY-CATCH/validation, ordered segment hashes | T-SQL quoting alone does not protect the client parser. Editing/skipping guards or a different invocation invalidates guarantees; SSMS is outside v1 | 030,036 |

## Source permissions

Metadata extraction requires CONNECT and database-scoped VIEW DEFINITION (or demonstrated equivalent), without requiring application SELECT. It issues no application-row queries. An otherwise read-only account may also have authorized SELECT, including the single source account used by build; SELECT alone must not cause extraction refusal. EXECUTE, DML, DDL, ownership and server administration remain prohibited. Verify coverage because invisible objects can be omitted silently by catalog APIs. Encrypted/inaccessible definitions block completeness.

Profiling additionally requires SELECT only on authorized tables/columns, plus needed metadata visibility. Its permission requirements remain separate from extraction, but a distinct profiling principal is optional. The owner approved one read-only source account for build's extraction and profiling stages. Source and destination accounts/credentials remain separate. No stored procedure execution or arbitrary user SQL. Effective permissions must include role memberships and object ownership; validate absence of DML/DDL/EXECUTE/IMPERSONATE/CONTROL paths as far as introspection permits and document unresolved capability as a refusal. Read-only intent connection flags are not authorization. Row-level security/masking can distort counts; detect and reject unless a supported, documented interpretation exists. Views with unsafe user-defined functions are not profiling targets. Do not elevate automatically.

Destination: operator provisions isolated engine and create-database authority. After creation use a new-database-scoped deployment context for supported object DDL/DML/validation. No DROP DATABASE command. An inability to see whether a target exists or corroborate identity is a refusal, not proof of absence. Application-required users/grants/EXECUTE AS cannot be copied; their dependencies block until an approved safe design exists.

## Profiling disclosure policy

Proposed single v1 privacy policy: k defaults to 20, operator can increase it; no alternate weaker privacy mode. Below k, suppress the whole statistic server-side. Counts that expose a cohort or its complement below k are suppressed; apply primary and complementary suppression across every released bucket/total combination. Distinct counts and null percentages are released only when both their value and supporting population pass the metric-specific disclosure check; exclude key columns/near-unique columns from distinct profiling where it discloses unnecessarily. Relationship cardinality uses grouped fan-out counts without exporting group keys, then coarsens/suppresses counts of groups.

Use a fixed reviewed bucket grid (for example decade-wide numeric magnitudes and calendar years), not buckets derived from exact source minima/maxima. String lengths are counts in length ranges, never text. Date/time/numeric computations stay database-side. Suppression reasons reveal only policy status, not hidden small values. Do not receive exact small counts and then redact locally. Query-shape design must account for aggregate sums revealing suppressed cells; task 018 proves disclosure-safe release rules on synthetic neighboring datasets. No guarantee against arbitrary repeated-query differencing is made; v1 does not implement a privacy-budget service.

All input schema/profile/configuration, explicit records and scratch should have restrictive local permissions. v1 does not promise application-managed encryption at rest. Store them in an operator-protected directory; no automatic commits/uploads. Reports omit sensitive names where possible but object locations can still identify business concepts; they too require review.

## Security regression strategy

Use fabricated source databases with canary secrets in row strings, numeric/date extrema, key values, module bodies, exception text and credentials. Verify no prohibited value appears in profile/config/reports/logs/scratch/script output. Detected module credential literals block schema-bundle publication; only redacted findings are written. Raw native schema may retain other confidential metadata/literals, which must be flagged/reviewed and blocked from deployment when findings require it. Do not claim static analysis detects every unknown secret. Aggregate channel tests inspect returned SQL result shapes, not merely final JSON. Record source and pre-existing destination schema/data hashes before/after operations. Attack expression depth/size, duplicate properties, identifier quoting, Unicode/collation, SQL comments/dynamic SQL/synonyms, races, cancellation during commit, and script runner segment failures. No test connects to client data.

Task completion requires evidence, not a generic security checklist. Document residual risks and operational requirements in release docs; never claim complete anonymity, complete static safety or enforceable safety after script modification.
