# SyntheticDb implementation plan

> **For agentic workers:** Execute only the owner-authorized task or named sequence. Use superpowers:executing-plans for inline implementation; use subagent-driven-development only if the owner chooses it. Checklist steps live in each detailed task. Do not start execution from this planning session.

**Goal:** Recreate supported SQL Server application schemas with privacy-first profile-informed reproducible synthetic records, through reusable libraries and a create-only CLI.

**Architecture:** Four projects (Core, Engine, SqlServer, CLI), versioned independent artifacts, native/provider-neutral schema separation, sequential streaming and explicit destination/transaction boundaries. Security gates precede every source or destination operation.

**Tech stack proposed:** C#, net11.0, SDK11.0.100, C#15, preview Runtime Async, SqlClient/Dapper, SMO subject to comparison spike, ScriptDom, optional Bogus, restricted NCalc AST subject to safety spike, xUnit/FsCheck/Testcontainers.

**Spec:** [REQUIREMENTS](../REQUIREMENTS.md), [ARCHITECTURE](../ARCHITECTURE.md), [CONTRACTS](../CONTRACTS.md), [SECURITY](../SECURITY.md), [SUPPORT-MATRIX](../SUPPORT-MATRIX.md). Requirements are established by idea.md; mechanisms and exact support proposals await owner approval.

## Global constraints

- Planning only until owner approval; no production/client data, installations, code scaffolding or publication in this session.
- Mandatory target `net11.0`; `<Features>runtime-async=on</Features>` (append to existing flags); global nullable, compiler/selected analyzer warnings as errors.
- SQL Server2022/2025 only; Windows/Linux/macOS client support is a target verified per actual test cell.
- Metadata extraction never retrieves application rows; enabled profiling is separate read-only aggregate access and never exports prohibited source values.
- Profiling enabled by default in source-acquisition build workflow, explicitly disableable; generation works offline without it in Fixed mode.
- Create-only authorized destination; no existing database mutation, drop, force, append, resume, or automatic cleanup.
- Strict offline/online preflight before creation; supported transactional work rolls back, failed new DB is retained and accurately reported.
- Independent table seeds, sequential streaming, bounded RAM/key tracking; no hidden global random or parallel infrastructure.
- Every required constraint enabled and trusted at success; every supported schema object reproduced, unsupported required features block.
- No external services/AI/telemetry, arbitrary code, dynamic plugin loading, workspaces/archives, other output/database formats or UI.

## Review focus

These five cross-cutting failure classes are assigned explicit tests, not left for a final generic review:

| Failure class | Expected behavior | Owning assertions |
|---|---|---|
| Alias/race/hidden metadata makes a source or existing target look new | Refuse without writes | T009.IdentityCases / ExistingAndRace |
| Tiny/complementary profile cells reconstruct excluded source values | Suppress in SQL before transfer; missing stays unavailable | T018.NeighboringDatasets / CompositionCases, T020.Buckets |
| Collation/composite/shared keys or decimal38 exceed naive CLR assumptions | Exact feasible domains or fail before creation | T012.SqlBoundaries, T017.TupleSemantics / SharedDomains / CollationEquality |
| Trigger/default/cycle behavior changes with batches or hides untrusted constraints | Explicit support policy, trusted final validation, no incomplete success | T016.NonNullableCycle, T031.BatchAndState, T033.IntegrityChecks |
| Failure/cancellation loses the connection during commit | Known rollback or explicit unknown outcome; never auto-drop/adopt | T034.AmbiguousCommit / ResourceCleanup |

## Milestones and execution order

Eight milestones, 42 tasks. Relative effort S/M indicates implementation uncertainty/scope, not elapsed-time promises. Research tasks may reveal a need for smaller added tasks; revise traceability and seek review before scope expansion.

| Milestone | Tasks | Exit checkpoint |
|---|---|---|
| M0 Foundation/feasibility | 001–005 | SDK/dependency/DDL evidence, empty tested solution, secure connection/artifact contracts |
| M1 First safe vertical slice | 006–010 | One-table extraction->review->offline plan->new validated database, no source connection for generation |
| M2 Deterministic relational generation | 011–017 | Native scalar bounds, counts/selection/explicit records, unique/composite/alternate/cyclic key integrity |
| M3 Privacy-informed workflow | 018–021 | SQL-side disclosure policy and permitted distributions feed editable rules |
| M4 Declarative constraints and bounded keys | 022–026 | Safe typed expressions, feasible constraints, finite-memory key spill |
| M5 Application schema and scripts | 027–032 | Native object fidelity, trigger/advanced-feature dispositions and guarded scripts |
| M6 Validation/resilience/platform evidence | 033–038 | Final integrity, failure/cancellation, complete CLI, adversarial/resource/platform evidence |
| M7 Distribution readiness | 039–042 | Local/CI quality, public API/version policy, packages/licenses/installation and operator review; no publish |

Recommended execution is task number order, which is topological. Independent branches (privacy018 after005; expression022 after005; index027 after025) can be scheduled earlier only when explicitly authorized and all security/dependency gates hold. A task may not use unimplemented later capabilities: early slices must reject them explicitly. Owner-approved verification split: task038 tests built CLI/library platform behavior; task041 tests package installation/consumption/execution across supported platform cells after task040. Package compatibility remains a release gate without introducing a reverse dependency.

## Task index

| Task | Milestone | Description / acceptance outcome | Dependencies | Requirements | Effort | Specification |
|---|---|---|---|---|---|---|
| TASK-001: Verify platform and dependency baseline | M0 | Record exact SDK/language/Runtime Async settings and a proposed direct/transitive dependency selection with license/advisory/platform evidence before creating projects. | Owner approval | R01,R02,R38,R39,R48,R49,R51,R52 | S | [Details](tasks/TASK-001.md) |
| TASK-002: Create minimal solution and local quality baseline | M0 | An empty four-project net11.0 solution builds under the pinned SDK, with unit/property runner and locked centralized dependencies. | TASK-001 | R02,R03,R38,R40,R45,R47,R50 | M | [Details](tasks/TASK-002.md) |
| TASK-003: Prove schema tooling and transaction feasibility | M0 | Choose SMO or DacFx using a synthetic object corpus on SQL 2022/2025, with evidence for metadata-only extraction, completeness, security exclusions and deployment phases. | TASK-002 | R05,R06,R27,R34,R38,R41,R51,R52 | M | [Details](tasks/TASK-003.md) |
| TASK-004: Implement credential-safe connection and diagnostics boundaries | M0 | Connection input and diagnostics cannot expose credentials or raw database error literals and enforce TLS/certificate validation defaults. | TASK-002 | R07,R25,R31,R32,R33,R37,R43 | M | [Details](tasks/TASK-004.md) |
| TASK-005: Define and validate versioned artifacts | M0 | Round-trip independent structured/native schemas with canonical fingerprints and strict version/resource validation. | TASK-002, TASK-004 | R03,R06,R12,R20,R30,R31,R36 | M | [Details](tasks/TASK-005.md) |
| TASK-006: Deliver metadata-only extraction command | M1 | extract writes ordinary table/schema/type/key artifacts and complete object inventory without application SELECT. | TASK-003, TASK-004, TASK-005 | R03,R04,R05,R06,R41 | M | [Details](tasks/TASK-006.md) |
| TASK-007: Block unsafe native schema through parsed security analysis | M1 | Security findings cover all native definitions before any deployment, with fail-closed object/dependency classification and redacted locations. | TASK-003, TASK-005, TASK-006 | R06,R20,R31,R33,R34,R35,R43 | M | [Details](tasks/TASK-007.md) |
| TASK-008: Propose fixed-count rules and offline preflight | M1 | An extracted simple schema produces editable rules and a frozen offline plan; no database is contacted. | TASK-005, TASK-007 | R04,R10 | M | [Details](tasks/TASK-008.md) |
| TASK-009: Enforce create-only destination authorization | M1 | Online checks authorize only a new name on an explicitly isolated allowed environment, rejecting source/existing/uncertain identities. | TASK-004, TASK-005, TASK-007 | R19,R20,R24,R25,R32,R33,R43,R52 | M | [Details](tasks/TASK-009.md) |
| TASK-010: Complete first safe direct-output vertical slice | M1 | Disconnected-source extract -> configure -> validate -> generate creates and validates a new ordinary one-table database with fixed integer/string/bool data. | TASK-006, TASK-007, TASK-008, TASK-009 | R03,R04,R22,R24,R25,R26,R27,R28,R37,R41,R42 | M | [Details](tasks/TASK-010.md) |
| TASK-011: Pin deterministic table seeds and random sequence | M2 | Identical inputs reproduce logical values independently per table and batch size with documented seed/PRNG vectors. | TASK-010 | R11,R29,R40 | M | [Details](tasks/TASK-011.md) |
| TASK-012: Implement bounded native scalar generators | M2 | Supported scalar types produce finite, bounded, target-valid values including SQL precision beyond CLR decimal. | TASK-011 | R11,R12,R29,R40 | M | [Details](tasks/TASK-012.md) |
| TASK-013: Resolve explicit records, selected tables and volumes | M2 | Fixed/Proportional/FullScale counts and explicit/selected tables resolve deterministically with missing/suppressed states preserved. | TASK-012 | R15,R16,R17,R20 | M | [Details](tasks/TASK-013.md) |
| TASK-014: Allocate unique synthetic key domains | M2 | Generated PK/UNIQUE domains map row ordinals injectively with finite-capacity checks before database creation. | TASK-012, TASK-013 | R18,R40 | M | [Details](tasks/TASK-014.md) |
| TASK-015: Generate acyclic relational tables | M2 | Topologically ordered parent/child and join-table streams preserve supported simple foreign keys. | TASK-013, TASK-014 | R15,R17,R18 | M | [Details](tasks/TASK-015.md) |
| TASK-016: Support cyclic and self-referencing components | M2 | Self and mutually dependent tables load using preallocated keys and deferred validated FK creation. | TASK-015 | R18,R19,R40,R41 | M | [Details](tasks/TASK-016.md) |
| TASK-017: Support composite, alternate and shared key relationships | M2 | Ordered composite/alternate FK tuples, multiple edges and shared-column key constraints use one feasible allocation. | TASK-014, TASK-015, TASK-016 | R16,R18,R19,R29 | M | [Details](tasks/TASK-017.md) |
| TASK-018: Specify and enforce aggregate disclosure policy | M3 | All profiler queries and releases enforce one privacy-first policy with SQL-side small/cohort/complement suppression. | TASK-004, TASK-005 | R07,R08,R09,R31,R33,R43,R52 | M | [Details](tasks/TASK-018.md) |
| TASK-019: Profile counts and null/distinct statistics | M3 | profile independently exports only policy-permitted counts/rates with exclusions, coverage and cancellation. | TASK-006, TASK-018 | R07,R08,R09,R30,R41 | M | [Details](tasks/TASK-019.md) |
| TASK-020: Profile coarsened distributions and cardinalities | M3 | String lengths, numeric/date distributions and relationship fan-out export only coarsened suppressed aggregate cells. | TASK-018, TASK-019 | R07,R08,R09 | M | [Details](tasks/TASK-020.md) |
| TASK-021: Generate profile-informed semantic proposals | M3 | Editable proposals use permitted distributions/name heuristics and locale datasets without copying original categories. | TASK-013, TASK-019, TASK-020 | R10,R11,R15,R29 | M | [Details](tasks/TASK-021.md) |
| TASK-022: Prove restricted expression library suitability | M4 | Select a maintained expression parser that can implement the exact restricted grammar with controllable AST/precision/security limits. | TASK-001, TASK-005 | R13,R14,R38,R51,R52 | M | [Details](tasks/TASK-022.md) |
| TASK-023: Implement typed bounded expression evaluation | M4 | Approved expressions evaluate deterministically over typed current-row scalar cells within fixed budgets. | TASK-012, TASK-022 | R12,R13,R14,R33,R40,R43 | M | [Details](tasks/TASK-023.md) |
| TASK-024: Plan expression dependencies and fail preflight | M4 | Calculated rules run in deterministic column DAG order and unresolved/cyclic references block before destination creation. | TASK-008, TASK-023 | R14,R20 | M | [Details](tasks/TASK-024.md) |
| TASK-025: Resolve CHECK, defaults and computed-column constraints | M4 | Supported checks/defaults/computed definitions produce a feasible generation plan; unsupported required semantics refuse explicitly. | TASK-017, TASK-024 | R20,R21 | M | [Details](tasks/TASK-025.md) |
| TASK-026: Bound key tracking with quota-limited spill | M4 | Large explicit/alternate/unique key populations use bounded memory and finite scratch storage with deterministic results. | TASK-014, TASK-017, TASK-025 | R18,R22,R27,R28,R44,R52 | M | [Details](tasks/TASK-026.md) |
| TASK-027: Reproduce native indexes, collations and settings | M5 | Indexes, filtered uniqueness and relevant whitelisted database settings survive extraction/deployment without production infrastructure. | TASK-003, TASK-025 | R05,R21 | M | [Details](tasks/TASK-027.md) |
| TASK-028: Reproduce safe local modules, types and synonyms | M5 | Views/procedures/functions, alias/table types and same-database synonyms deploy in dependency-safe order if inspectable and security-safe. | TASK-007, TASK-027 | R05,R21,R34,R35 | M | [Details](tasks/TASK-028.md) |
| TASK-029: Preserve identity and sequence semantics safely | M5 | Synthetic explicit/allocated keys preserve identity and shared sequence definitions and leave valid subsequent application inserts. | TASK-014, TASK-017, TASK-027 | R05,R21,R22,R29 | M | [Details](tasks/TASK-029.md) |
| TASK-030: Emit guarded streaming SQL deployment scripts | M5 | SQL output streams deterministic schema/data segments plus a guarded single-session runner that validates before commit. | TASK-010, TASK-017, TASK-025, TASK-028, TASK-029 | R16,R23,R25,R28,R30,R34,R42,R44 | M | [Details](tasks/TASK-030.md) |
| TASK-031: Implement reviewed trigger loading policy | M5 | Required safe triggers preserve documented application behavior during generation without hidden bypasses or batch-dependent logical output. | TASK-028, TASK-029, TASK-030 | R05,R21,R22,R29,R41,R52 | M | [Details](tasks/TASK-031.md) |
| TASK-032: Resolve temporal and advanced-feature support gates | M5 | Every investigated advanced feature has an evidenced supported path or a tested blocking classification with accurate application-ready limits. | TASK-003, TASK-025, TASK-028, TASK-031 | R05,R11,R20,R21,R51,R52 | M | [Details](tasks/TASK-032.md) |
| TASK-033: Validate complete generated database before commit | M6 | Mandatory final validation checks intended supported schema, planned rows, constraints and integrity in the active transaction. | TASK-016, TASK-017, TASK-025, TASK-027, TASK-028, TASK-029, TASK-031, TASK-032 | R05,R17,R19,R20,R22,R41 | M | [Details](tasks/TASK-033.md) |
| TASK-034: Prove cancellation, rollback and ambiguous outcomes | M6 | Every failure/cancellation phase has an accurate database/transaction/report disposition without destructive cleanup. | TASK-010, TASK-026, TASK-030, TASK-033 | R22,R24,R26,R27,R37,R42 | M | [Details](tasks/TASK-034.md) |
| TASK-035: Finalize independent CLI workflows and stable diagnostics | M6 | All documented commands are thin, source-decoupled, noninteractive and support stable reports/exit codes. | TASK-019, TASK-021, TASK-024, TASK-030, TASK-033, TASK-034 | R04,R07,R23,R26,R30,R36,R37,R42,R47 | M | [Details](tasks/TASK-035.md) |
| TASK-036: Add cross-feature invariant and security regressions | M6 | Adversarial/property suites exercise confidentiality, destination preservation, expression isolation and determinism across workflows. | TASK-007, TASK-009, TASK-018, TASK-023, TASK-033, TASK-034, TASK-035 | R08,R09,R14,R23,R24,R25,R26,R29,R31,R33,R34,R36,R40,R43,R45 | M | [Details](tasks/TASK-036.md) |
| TASK-037: Measure bounded-memory and large-volume behavior | M6 | Reproducible 10k/1m/10m scenarios document observed heap/process/scratch/log/throughput/cancellation limits. | TASK-026, TASK-030, TASK-034, TASK-036 | R27,R28,R37,R44,R52 | M | [Details](tasks/TASK-037.md) |
| TASK-038: Validate supported client and database platform cells | M6 | Windows/Linux/macOS clients and SQL2022/2025 cells have explicit actual test evidence or an unclaimed status. | TASK-001, TASK-033, TASK-035, TASK-036 | R02,R32,R41,R45,R51 | M | [Details](tasks/TASK-038.md) |
| TASK-039: Automate locally reproducible quality gates and CI | M7 | Local commands and proposed GitHub Actions enforce build/style/tests/dependency/secrets/architecture gates consistently. | TASK-002, TASK-035, TASK-036, TASK-038 | R03,R38,R45 | M | [Details](tasks/TASK-039.md) |
| TASK-040: Stabilize public library API and semantic versions | M7 | Reusable libraries and global/local tool share one explicit semantic version and documented minimal public surface. | TASK-035, TASK-039 | R46 | M | [Details](tasks/TASK-040.md) |
| TASK-041: Verify packages, licenses and private-feed installation | M7 | Generated packages install and execute across supported platform cells in isolated global/local/private-feed scenarios with audited license/advisory graph. | TASK-038, TASK-039, TASK-040 | R02,R38,R39,R42,R45,R46,R51 | M | [Details](tasks/TASK-041.md) |
| TASK-042: Verify v1 acceptance and finalize operator documentation | M7 | Owner receives a traceable release candidate report matching actual support, behavior and evidence; no publication occurs. | TASK-037, TASK-038, TASK-039, TASK-041 | R01,R31,R32,R33,R35,R36,R39,R46,R47,R48,R49,R50,R52,R53 | M | [Details](tasks/TASK-042.md) |

## Dependency graph

Every edge is a prerequisite. The task index is authoritative; graph identifiers omit TASK- for readability.

```mermaid
flowchart TD
  T001 --> T002
  T002 --> T003
  T002 --> T004
  T002 --> T005
  T004 --> T005
  T003 --> T006
  T004 --> T006
  T005 --> T006
  T003 --> T007
  T005 --> T007
  T006 --> T007
  T005 --> T008
  T007 --> T008
  T004 --> T009
  T005 --> T009
  T007 --> T009
  T006 --> T010
  T007 --> T010
  T008 --> T010
  T009 --> T010
  T010 --> T011
  T011 --> T012
  T012 --> T013
  T012 --> T014
  T013 --> T014
  T013 --> T015
  T014 --> T015
  T015 --> T016
  T014 --> T017
  T015 --> T017
  T016 --> T017
  T004 --> T018
  T005 --> T018
  T006 --> T019
  T018 --> T019
  T018 --> T020
  T019 --> T020
  T013 --> T021
  T019 --> T021
  T020 --> T021
  T001 --> T022
  T005 --> T022
  T012 --> T023
  T022 --> T023
  T008 --> T024
  T023 --> T024
  T017 --> T025
  T024 --> T025
  T014 --> T026
  T017 --> T026
  T025 --> T026
  T003 --> T027
  T025 --> T027
  T007 --> T028
  T027 --> T028
  T014 --> T029
  T017 --> T029
  T027 --> T029
  T010 --> T030
  T017 --> T030
  T025 --> T030
  T028 --> T030
  T029 --> T030
  T028 --> T031
  T029 --> T031
  T030 --> T031
  T003 --> T032
  T025 --> T032
  T028 --> T032
  T031 --> T032
  T016 --> T033
  T017 --> T033
  T025 --> T033
  T027 --> T033
  T028 --> T033
  T029 --> T033
  T031 --> T033
  T032 --> T033
  T010 --> T034
  T026 --> T034
  T030 --> T034
  T033 --> T034
  T019 --> T035
  T021 --> T035
  T024 --> T035
  T030 --> T035
  T033 --> T035
  T034 --> T035
  T007 --> T036
  T009 --> T036
  T018 --> T036
  T023 --> T036
  T033 --> T036
  T034 --> T036
  T035 --> T036
  T026 --> T037
  T030 --> T037
  T034 --> T037
  T036 --> T037
  T001 --> T038
  T033 --> T038
  T035 --> T038
  T036 --> T038
  T002 --> T039
  T035 --> T039
  T036 --> T039
  T038 --> T039
  T035 --> T040
  T039 --> T040
  T038 --> T041
  T039 --> T041
  T040 --> T041
  T037 --> T042
  T038 --> T042
  T039 --> T042
  T041 --> T042
```

## Per-task execution cycle

- [ ] Read task, requirement subclauses, approved ADRs and current PROGRESS evidence.
- [ ] Verify completed dependencies and tools/permissions; obtain missing assistance before work.
- [ ] Restate goal/assumptions/risks and exact file scope.
- [ ] Add the named failing tests with assertions from that task; run and verify the intended missing behavior.
- [ ] Implement the smallest scoped change, run focused tests, refactor and rerun relevant checks.
- [ ] Execute required real SQL/CLI/security/resource checks, warning-clean build and formatting; no empty/skipped tests counted as passes.
- [ ] Review result against exact acceptance criteria, update docs/PROGRESS and report remaining risk.

Documentation/research-only tasks001/042 use evidence review rather than artificial Red/Green code or nonexistent build commands. Commits are optional owner-directed review units, not automatic steps. Every code task leaves the existing solution buildable/testable.

## Decisions and gates

[ADR001](../adr/ADR-001.md): platform/style/license conflict; [ADR002](../adr/ADR-002.md): extraction stack; [ADR003](../adr/ADR-003.md): lifecycle; [ADR004](../adr/ADR-004.md): profiling; [ADR005](../adr/ADR-005.md): expressions; [ADR006](../adr/ADR-006.md): seeds/spill; [ADR007](../adr/ADR-007.md): boundaries/artifacts; [ADR008](../adr/ADR-008.md): native behavior/scripts. ADRs001/004/008 contain scoped owner-accepted resolutions; their remaining proposals and all other ADRs are still gated. The package and implementation tasks are not approved as a whole. See [owner decision record](REVIEW.md). Investigations001/003/022/032 produce evidence and can block dependent implementation; they are not permission to remove mandatory requirements. Full risk/approval list: [RISKS](../RISKS.md).

## Validation and traceability

Requirements-to-task mapping is authoritative in REQUIREMENTS; task requirements and this index must agree. [PROGRESS](PROGRESS.md) is the sole task-status source. [REVIEW](REVIEW.md) records the current planning audit. Artifact JSON Schemas, actual source/tests, SDK pin and package locks are future task deliverables, not files already created by planning.

Recommended first task after approval: **TASK-001**, verify the exact platform/dependency decisions. Then002 creates the minimal solution,003 proves schema tooling, and010 completes the first safe workflow. Do not begin now.

