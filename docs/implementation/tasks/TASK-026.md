# TASK-026: Bound key tracking with quota-limited spill

Milestone: M4. Relative effort: M; not a calendar estimate. Status: Not Started.

## Objective

Large explicit/alternate/unique key populations use bounded memory and finite scratch storage with deterministic results.

## Context

This is one increment in the proposed [master plan](../PLAN.md). Read [architecture](../../ARCHITECTURE.md), [contracts](../../CONTRACTS.md), [security](../../SECURITY.md), [support matrix](../../SUPPORT-MATRIX.md) and [research](../../RESEARCH.md) before implementation. Only this task is authorized when selected; the whole v1 scope is not automatically enabled.

## Related requirements

[R18](../../REQUIREMENTS.md), [R22](../../REQUIREMENTS.md), [R27](../../REQUIREMENTS.md), [R28](../../REQUIREMENTS.md), [R44](../../REQUIREMENTS.md), [R52](../../REQUIREMENTS.md). Their full subclauses apply, including security and version1 exclusions.

## Dependencies

[TASK-014](TASK-014.md), [TASK-017](TASK-017.md), [TASK-025](TASK-025.md)

Dependencies must be Completed with evidence. Planning package approval is a prerequisite for all work. Apply [ADR-001](../../adr/ADR-001.md) platform/style resolution, [ADR-007](../../adr/ADR-007.md) contracts, and the feature ADRs indexed in [PLAN](../PLAN.md). Investigation decisions must be accepted before dependent production code; approve the investigation itself without pre-approving its outcome. Unresolved gates are in [RISKS](../../RISKS.md).

## Scope

Use chunk-sort/merge and deterministic on-disk tuple index; no new embedded database dependency without ADR. RAM default index 32MiB and scratch 10GiB from CONTRACTS; bytes checked before writes.

## Out of scope

No unrelated feature completion, new database provider/UI/AI integration, arbitrary plugin code, replacement/drop/append/resume, or unbounded data buffers. No access to client/production data. Do not silently change mandatory requirements to make tests pass.

## Functional requirements

- Large explicit/alternate/unique key populations use bounded memory and finite scratch storage with deterministic results.
- The exact scenario assertions under Required tests are the observable contract; failure must be explicit and actionable.
- Preserve the independently executable operation boundaries; no hidden source access during generation.

## Technical requirements

Follow approved net11.0/C#15/Runtime Async settings and existing naming/formatting. Use typed immutable public models, exact numeric domains, ordinal ordering where specified, cancellation for I/O/long work, and finite resource limits. Dependencies remain centrally pinned and audited. New SQL behavior is verified against real isolated supported engines.

### Interfaces

Consumes the immutable models/operation contracts from CONTRACTS and completed dependency tasks; modifies only the named feature's responsibilities. Record any new public signature in CONTRACTS before its first consumer. Do not add an interface solely to wrap a library.

## Security considerations

Apply SECURITY threat controls before any risky operation. Synthetic fixtures only; no source rows/keys/credentials in outputs or raw database exception messages. Quote identifiers, parameterize values and reject unknown executable constructs. Online work requires isolated authorized environments and distinct principals; never adopt an existing database or delete an incomplete one. Decline unsafe/unsupported required input before creation where its condition is knowable.

## Implementation guidance

Use chunk-sort/merge and deterministic on-disk tuple index; no new embedded database dependency without ADR. RAM default index 32MiB and scratch 10GiB from CONTRACTS; bytes checked before writes. Generated-only data in ACL-protected scratch; no source keys. Index equality must use the approved SQL semantics. No runtime checkpoint/resume.

Use only the deliverable files listed below and narrowly necessary companion immutable models/fixtures. If this becomes more than one independently reviewable feature or requires a new dependency/architectural exception, split/specify it before implementation. No speculative skeletons for subsequent tasks.

## Required tests

- [ ] **T026.MemoryBound**: 10x row growth uses fixed configured buffers rather than 10x managed heap; record measured envelope.
- [ ] **T026.SpillCorrectness**: external sorted index detects composite/collation duplicates and resolves parent ordinals identically to small in-memory case.
- [ ] **T026.QuotaAndCancel**: disk quota/full/error/cancel stops, rolls back active output and cleans only current-run scratch or reports leftover.

Place tests under namespace `SyntheticDb.Tests.T026` (or matching IntegrationTests/CliTests namespace) so the focused command is executable. For properties, retain failing seeds; for SQL semantics, run both engines. Each regression has concrete input and expected output/refusal as stated above.

## Acceptance criteria

- [ ] 10x row growth uses fixed configured buffers rather than 10x managed heap; record measured envelope; record the observed evidence.
- [ ] external sorted index detects composite/collation duplicates and resolves parent ordinals identically to small in-memory case; record the observed evidence.
- [ ] disk quota/full/error/cancel stops, rolls back active output and cleans only current-run scratch or reports leftover; record the observed evidence.

## Definition of done

- [ ] All acceptance criteria below and the relevant tests pass; skipped/unavailable prerequisites are recorded as blockers, not passes.
- [ ] Release solution build is warning-clean; format and applicable architecture/security/dependency gates pass.
- [ ] Update contracts/support matrix/ADR when this task's approved boundary changes; preserve original source idea/style/license.
- [ ] Record exact commands, outcomes, environment and limitations in PROGRESS; no unrelated task, install, commit or publication.

### Verification commands

`dotnet test tests/SyntheticDb.Tests/SyntheticDb.Tests.csproj -c Release --filter "FullyQualifiedName~T026"`

`dotnet test tests/SyntheticDb.IntegrationTests/SyntheticDb.IntegrationTests.csproj -c Release --filter "FullyQualifiedName~T026"`

Then `dotnet build SyntheticDb.slnx -c Release --no-restore` and `dotnet format SyntheticDb.slnx --verify-no-changes --no-restore`. Task002 first performs an authorized restore to establish lock files; subsequent checks use locked restore. Required SQL engine cases are 2022 and 2025; missing infrastructure is Blocked, never silently skipped.

Expected: every selected test passes with a nonzero executed test count; build succeeds with zero warnings/errors and format exits0. An empty test filter is a failed verification. Run broader existing tests only as needed to validate affected behavior; milestone gates require their full applicable suites.

## Expected deliverables

- Create/modify `src/SyntheticDb.Engine/Generation/KeyIndex.cs`.
- Create/modify `src/SyntheticDb.Engine/Generation/SortedSpillKeyIndex.cs`.
- Create/modify `tests/SyntheticDb.Tests/T026/SpillTests.cs`.
- Create/modify `tests/SyntheticDb.IntegrationTests/T026/LargeKeyTests.cs`.

The listed tests own this task's assertions. Additional single-purpose companion files are permitted only within this scope; report the actual list on completion.

## Progress tracking

Update [PROGRESS](../PROGRESS.md) row TASK-026: Not Started -> In Progress -> Completed only when required evidence passes, otherwise Blocked with the missing tool/decision/infrastructure and next action. Record start/completion dates, verification commands/results, issues, blocker and ADR references. Do not mark planning document creation as completed implementation. Do not create runtime checkpoints or automatically proceed to an unrelated task.

