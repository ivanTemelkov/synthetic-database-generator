# TASK-032: Resolve temporal and advanced-feature support gates

Milestone: M5. Relative effort: M; not a calendar estimate. Status: Not Started.

## Objective

Every investigated advanced feature has an evidenced supported path or a tested blocking classification with accurate application-ready limits.

## Context

This is one increment in the proposed [master plan](../PLAN.md). Read [architecture](../../ARCHITECTURE.md), [contracts](../../CONTRACTS.md), [security](../../SECURITY.md), [support matrix](../../SUPPORT-MATRIX.md) and [research](../../RESEARCH.md) before implementation. Only this task is authorized when selected; the whole v1 scope is not automatically enabled.

## Related requirements

[R05](../../REQUIREMENTS.md), [R11](../../REQUIREMENTS.md), [R20](../../REQUIREMENTS.md), [R21](../../REQUIREMENTS.md), [R51](../../REQUIREMENTS.md), [R52](../../REQUIREMENTS.md). Their full subclauses apply, including security and version1 exclusions.

## Dependencies

[TASK-003](TASK-003.md), [TASK-025](TASK-025.md), [TASK-028](TASK-028.md), [TASK-031](TASK-031.md)

Dependencies must be Completed with evidence. Planning package approval is a prerequisite for all work. Apply [ADR-001](../../adr/ADR-001.md) platform/style resolution, [ADR-007](../../adr/ADR-007.md) contracts, and the feature ADRs indexed in [PLAN](../PLAN.md). Investigation decisions must be accepted before dependent production code; approve the investigation itself without pre-approving its outcome. Unresolved gates are in [RISKS](../../RISKS.md).

## Scope

Do not group implementation of all advanced types into this task. Run bounded feasibility fixtures; implementing a newly approved substantial feature requires separate task specification and plan update before coding.

## Out of scope

No unrelated feature completion, new database provider/UI/AI integration, arbitrary plugin code, replacement/drop/append/resume, or unbounded data buffers. No access to client/production data. Do not silently change mandatory requirements to make tests pass.

## Functional requirements

- Every investigated advanced feature has an evidenced supported path or a tested blocking classification with accurate application-ready limits.
- The exact scenario assertions under Required tests are the observable contract; failure must be explicit and actionable.
- Preserve the independently executable operation boundaries; no hidden source access during generation.

## Technical requirements

Follow approved net11.0/C#15/Runtime Async settings and existing naming/formatting. Use typed immutable public models, exact numeric domains, ordinal ordering where specified, cancellation for I/O/long work, and finite resource limits. Dependencies remain centrally pinned and audited. New SQL behavior is verified against real isolated supported engines.

### Interfaces

Consumes the immutable models/operation contracts from CONTRACTS and completed dependency tasks; modifies only the named feature's responsibilities. Record any new public signature in CONTRACTS before its first consumer. Do not add an interface solely to wrap a library.

## Security considerations

Apply SECURITY threat controls before any risky operation. Synthetic fixtures only; no source rows/keys/credentials in outputs or raw database exception messages. Quote identifiers, parameterize values and reject unknown executable constructs. Online work requires isolated authorized environments and distinct principals; never adopt an existing database or delete an incomplete one. Decline unsafe/unsupported required input before creation where its condition is knowable.

## Implementation guidance

Do not group implementation of all advanced types into this task. Run bounded feasibility fixtures; implementing a newly approved substantial feature requires separate task specification and plan update before coding. Unsupported classification is legitimate under strict matrix, but cannot silently remove an agreed support promise. Temporal server timestamps excluded from logical determinism if approved.

Use only the deliverable files listed below and narrowly necessary companion immutable models/fixtures. If this becomes more than one independently reviewable feature or requires a new dependency/architectural exception, split/specify it before implementation. No speculative skeletons for subsequent tasks.

## Required tests

- [ ] **T032.TemporalFixture**: current/history/period constraints and final versioning state either reproduce safely or block before creation.
- [ ] **T032.AdvancedInventory**: spatial/hierarchyid/XML/variant/encrypted/CLR/graph/ledger/memory/fulltext/CDC/2025 types each detected and classified.
- [ ] **T032.Strictness**: required unsupported object never yields partial success or an undocumented downgrade.

Place tests under namespace `SyntheticDb.Tests.T032` (or matching IntegrationTests/CliTests namespace) so the focused command is executable. For properties, retain failing seeds; for SQL semantics, run both engines. Each regression has concrete input and expected output/refusal as stated above.

## Acceptance criteria

- [ ] current/history/period constraints and final versioning state either reproduce safely or block before creation; record the observed evidence.
- [ ] spatial/hierarchyid/XML/variant/encrypted/CLR/graph/ledger/memory/fulltext/CDC/2025 types each detected and classified; record the observed evidence.
- [ ] required unsupported object never yields partial success or an undocumented downgrade; record the observed evidence.

## Definition of done

- [ ] All acceptance criteria below and the relevant tests pass; skipped/unavailable prerequisites are recorded as blockers, not passes.
- [ ] Release solution build is warning-clean; format and applicable architecture/security/dependency gates pass.
- [ ] Update contracts/support matrix/ADR when this task's approved boundary changes; preserve original source idea/style/license.
- [ ] Record exact commands, outcomes, environment and limitations in PROGRESS; no unrelated task, install, commit or publication.

### Verification commands

`dotnet test tests/SyntheticDb.IntegrationTests/SyntheticDb.IntegrationTests.csproj -c Release --filter "FullyQualifiedName~T032"`

Then `dotnet build SyntheticDb.slnx -c Release --no-restore` and `dotnet format SyntheticDb.slnx --verify-no-changes --no-restore`. Task002 first performs an authorized restore to establish lock files; subsequent checks use locked restore. Required SQL engine cases are 2022 and 2025; missing infrastructure is Blocked, never silently skipped.

Expected: every selected test passes with a nonzero executed test count; build succeeds with zero warnings/errors and format exits0. An empty test filter is a failed verification. Run broader existing tests only as needed to validate affected behavior; milestone gates require their full applicable suites.

## Expected deliverables

- Create/modify `tests/SyntheticDb.IntegrationTests/T032/AdvancedFeatureTests.cs`.
- Create/modify `src/SyntheticDb.SqlServer/Capabilities/AdvancedFeaturePolicy.cs`.
- Update/create `docs/SUPPORT-MATRIX.md`.
- Update/create `docs/implementation/evidence/TASK-032.md`.

The listed tests own this task's assertions. Additional single-purpose companion files are permitted only within this scope; report the actual list on completion.

## Progress tracking

Update [PROGRESS](../PROGRESS.md) row TASK-032: Not Started -> In Progress -> Completed only when required evidence passes, otherwise Blocked with the missing tool/decision/infrastructure and next action. Record start/completion dates, verification commands/results, issues, blocker and ADR references. Do not mark planning document creation as completed implementation. Do not create runtime checkpoints or automatically proceed to an unrelated task.

