# TASK-005: Define and validate versioned artifacts

Milestone: M0. Relative effort: M; not a calendar estimate. Status: Not Started.

## Objective

Round-trip independent structured/native schemas with canonical fingerprints and strict version/resource validation.

## Context

This is one increment in the proposed [master plan](../PLAN.md). Read [architecture](../../ARCHITECTURE.md), [contracts](../../CONTRACTS.md), [security](../../SECURITY.md), [support matrix](../../SUPPORT-MATRIX.md) and [research](../../RESEARCH.md) before implementation. Only this task is authorized when selected; the whole v1 scope is not automatically enabled.

## Related requirements

[R03](../../REQUIREMENTS.md), [R06](../../REQUIREMENTS.md), [R12](../../REQUIREMENTS.md), [R20](../../REQUIREMENTS.md), [R30](../../REQUIREMENTS.md), [R31](../../REQUIREMENTS.md), [R36](../../REQUIREMENTS.md). Their full subclauses apply, including security and version1 exclusions.

## Dependencies

[TASK-002](TASK-002.md), [TASK-004](TASK-004.md)

Dependencies must be Completed with evidence. Planning package approval is a prerequisite for all work. Apply [ADR-001](../../adr/ADR-001.md) platform/style resolution, [ADR-007](../../adr/ADR-007.md) contracts, and the feature ADRs indexed in [PLAN](../PLAN.md). Investigation decisions must be accepted before dependent production code; approve the investigation itself without pre-approving its outcome. Unresolved gates are in [RISKS](../../RISKS.md).

## Scope

Define immutable SchemaModel, SchemaBundle, typed scalar cells, ordered key tuples, OperationResult<T>, and request/result records from CONTRACTS. JSON Schema and runtime validation agree.

## Out of scope

No unrelated feature completion, new database provider/UI/AI integration, arbitrary plugin code, replacement/drop/append/resume, or unbounded data buffers. No access to client/production data. Do not silently change mandatory requirements to make tests pass.

## Functional requirements

- Round-trip independent structured/native schemas with canonical fingerprints and strict version/resource validation.
- The exact scenario assertions under Required tests are the observable contract; failure must be explicit and actionable.
- Preserve the independently executable operation boundaries; no hidden source access during generation.

## Technical requirements

Follow approved net11.0/C#15/Runtime Async settings and existing naming/formatting. Use typed immutable public models, exact numeric domains, ordinal ordering where specified, cancellation for I/O/long work, and finite resource limits. Dependencies remain centrally pinned and audited. New SQL behavior is verified against real isolated supported engines.

### Interfaces

Consumes the immutable models/operation contracts from CONTRACTS and completed dependency tasks; modifies only the named feature's responsibilities. Record any new public signature in CONTRACTS before its first consumer. Do not add an interface solely to wrap a library.

## Security considerations

Apply SECURITY threat controls before any risky operation. Synthetic fixtures only; no source rows/keys/credentials in outputs or raw database exception messages. Quote identifiers, parameterize values and reject unknown executable constructs. Online work requires isolated authorized environments and distinct principals; never adopt an existing database or delete an incomplete one. Decline unsafe/unsupported required input before creation where its condition is knowable.

## Implementation guidance

Define immutable SchemaModel, SchemaBundle, typed scalar cells, ordered key tuples, OperationResult<T>, and request/result records from CONTRACTS. Also define the minimal ProfileArtifact contract here, before tasks008/013 consume it: schema/policy fingerprints and table metrics with Available/Suppressed/Excluded/PermissionDenied/TimedOut/Unavailable status and nullable Int64 count. Missing/suppressed is never zero. This defines no profiling query or weaker release policy; task018 adds the privacy policy and profile JSON Schema before actual profiling. JSON Schema and runtime validation agree. No credentials/current source counters. Native object byte ranges/hashes bind phased deployment. Keep public interfaces minimal; no future providers.

Use only the deliverable files listed below and narrowly necessary companion immutable models/fixtures. If this becomes more than one independently reviewable feature or requires a new dependency/architectural exception, split/specify it before implementation. No speculative skeletons for subsequent tasks.

## Required tests

- [ ] **T005.CanonicalVectors**: reordered JSON properties preserve semantic fingerprint; changed SQL byte/ordered FK member changes binding.
- [ ] **T005.InvalidArtifacts**: duplicate properties, incompatible majors/provider/hash, unknown required capabilities, oversize/depth and path errors refuse.
- [ ] **T005.AtomicPublication**: interruption cannot produce a usable mixed schema/native pair or overwrite an existing input.

Place tests under namespace `SyntheticDb.Tests.T005` (or matching IntegrationTests/CliTests namespace) so the focused command is executable. For properties, retain failing seeds; for SQL semantics, run both engines. Each regression has concrete input and expected output/refusal as stated above.

## Acceptance criteria

- [ ] reordered JSON properties preserve semantic fingerprint; changed SQL byte/ordered FK member changes binding; record the observed evidence.
- [ ] duplicate properties, incompatible majors/provider/hash, unknown required capabilities, oversize/depth and path errors refuse; record the observed evidence.
- [ ] interruption cannot produce a usable mixed schema/native pair or overwrite an existing input; record the observed evidence.

## Definition of done

- [ ] All acceptance criteria below and the relevant tests pass; skipped/unavailable prerequisites are recorded as blockers, not passes.
- [ ] Release solution build is warning-clean; format and applicable architecture/security/dependency gates pass.
- [ ] Update contracts/support matrix/ADR when this task's approved boundary changes; preserve original source idea/style/license.
- [ ] Record exact commands, outcomes, environment and limitations in PROGRESS; no unrelated task, install, commit or publication.

### Verification commands

`dotnet test tests/SyntheticDb.Tests/SyntheticDb.Tests.csproj -c Release --filter "FullyQualifiedName~T005"`

Then `dotnet build SyntheticDb.slnx -c Release --no-restore` and `dotnet format SyntheticDb.slnx --verify-no-changes --no-restore`. Task002 first performs an authorized restore to establish lock files; subsequent checks use locked restore. Required SQL engine cases are 2022 and 2025; missing infrastructure is Blocked, never silently skipped.

Expected: every selected test passes with a nonzero executed test count; build succeeds with zero warnings/errors and format exits0. An empty test filter is a failed verification. Run broader existing tests only as needed to validate affected behavior; milestone gates require their full applicable suites.

## Expected deliverables

- Create/modify `src/SyntheticDb.Core/Model/SchemaModel.cs`.
- Create/modify `src/SyntheticDb.Core/Configuration/GenerationConfiguration.cs`.
- Create `src/SyntheticDb.Core/Profiling/ProfileArtifact.cs` and immutable metric/count records for offline consumers; task018 extends the policy contract.
- Create/modify `src/SyntheticDb.Engine/Artifacts/ArtifactReader.cs`.
- Create/modify `src/SyntheticDb.Engine/Artifacts/ArtifactWriter.cs`.
- Update/create `docs/schemas/schema-v1.schema.json`.
- Update/create `docs/schemas/generation-v1.schema.json`.
- Create/modify `tests/SyntheticDb.Tests/T005/ArtifactTests.cs`.

The listed tests own this task's assertions. Additional single-purpose companion files are permitted only within this scope; report the actual list on completion.

## Progress tracking

Update [PROGRESS](../PROGRESS.md) row TASK-005: Not Started -> In Progress -> Completed only when required evidence passes, otherwise Blocked with the missing tool/decision/infrastructure and next action. Record start/completion dates, verification commands/results, issues, blocker and ADR references. Do not mark planning document creation as completed implementation. Do not create runtime checkpoints or automatically proceed to an unrelated task.

