# TASK-001: Verify platform and dependency baseline

Milestone: M0. Relative effort: S; not a calendar estimate. Status: Not Started.

## Objective

Record exact SDK/language/Runtime Async settings and a proposed direct/transitive dependency selection with license/advisory/platform evidence before creating projects.

## Context

This is one increment in the proposed [master plan](../PLAN.md). Read [architecture](../../ARCHITECTURE.md), [contracts](../../CONTRACTS.md), [security](../../SECURITY.md), [support matrix](../../SUPPORT-MATRIX.md) and [research](../../RESEARCH.md) before implementation. Only this task is authorized when selected; the whole v1 scope is not automatically enabled.

## Related requirements

[R01](../../REQUIREMENTS.md), [R02](../../REQUIREMENTS.md), [R38](../../REQUIREMENTS.md), [R39](../../REQUIREMENTS.md), [R48](../../REQUIREMENTS.md), [R49](../../REQUIREMENTS.md), [R51](../../REQUIREMENTS.md), [R52](../../REQUIREMENTS.md). Their full subclauses apply, including security and version1 exclusions.

## Dependencies

No implementation dependencies. Owner approval of planning package and this task is required.

Dependencies must be Completed with evidence. Planning package approval is a prerequisite for all work. Apply [ADR-001](../../adr/ADR-001.md) platform/style resolution, [ADR-007](../../adr/ADR-007.md) contracts, and the feature ADRs indexed in [PLAN](../PLAN.md). Investigation decisions must be accepted before dependent production code; approve the investigation itself without pre-approving its outcome. Unresolved gates are in [RISKS](../../RISKS.md).

## Scope

Read-only checks and documentation only. Review package metadata without installing tools/dependencies.

## Out of scope

No product implementation, scaffolding, dependency installation or publication in this documentation/research task. No access to client/production data. Do not silently change mandatory requirements to make tests pass.

## Functional requirements

- Record exact SDK/language/Runtime Async settings and a proposed direct/transitive dependency selection with license/advisory/platform evidence before creating projects.
- The exact scenario assertions under Required tests are the observable contract; failure must be explicit and actionable.
- Preserve the independently executable operation boundaries; no hidden source access during generation.

## Technical requirements

Follow approved net11.0/C#15/Runtime Async settings and existing naming/formatting. Use typed immutable public models, exact numeric domains, ordinal ordering where specified, cancellation for I/O/long work, and finite resource limits. Dependencies remain centrally pinned and audited. New SQL behavior is verified against real isolated supported engines.

### Interfaces

Consumes the immutable models/operation contracts from CONTRACTS and completed dependency tasks; modifies only the named feature's responsibilities. Record any new public signature in CONTRACTS before its first consumer. Do not add an interface solely to wrap a library.

## Security considerations

Apply SECURITY threat controls before any risky operation. Synthetic fixtures only; no source rows/keys/credentials in outputs or raw database exception messages. Quote identifiers, parameterize values and reject unknown executable constructs. Online work requires isolated authorized environments and distinct principals; never adopt an existing database or delete an incomplete one. Decline unsafe/unsupported required input before creation where its condition is knowable.

## Implementation guidance

Read-only checks and documentation only. Review package metadata without installing tools/dependencies. Record lock-graph audit as unverified until restore is authorized. No speculative exact version claims. Missing tools or license information stops the affected selection.

Use only the deliverable files listed below and narrowly necessary companion immutable models/fixtures. If this becomes more than one independently reviewable feature or requires a new dependency/architectural exception, split/specify it before implementation. No speculative skeletons for subsequent tasks.

## Required tests

- [ ] **T001.SdkEvidence**: dotnet --list-sdks includes 11.0.100 and official documentation matches settings.
- [ ] **T001.DependencyEvidence**: every selected package has exact version, license and advisory disposition; unknown is not clean.
- [ ] **T001.ApprovalEvidence**: .NET style/GUID/license conflicts have owner dispositions or explicitly block affected tasks.

For documentation evidence, these are review checks rather than executable-test claims.

## Acceptance criteria

- [ ] dotnet --list-sdks includes 11.0.100 and official documentation matches settings; record the observed evidence.
- [ ] every selected package has exact version, license and advisory disposition; unknown is not clean; record the observed evidence.
- [ ] .NET style/GUID/license conflicts have owner dispositions or explicitly block affected tasks; record the observed evidence.

## Definition of done

- [ ] All acceptance criteria below and the relevant tests pass; skipped/unavailable prerequisites are recorded as blockers, not passes.
- [ ] Documentation/evidence checks pass. There is no solution yet; no build or test pass is claimed.
- [ ] Update contracts/support matrix/ADR when this task's approved boundary changes; preserve original source idea/style/license.
- [ ] Record exact commands, outcomes, environment and limitations in PROGRESS; no unrelated task, install, commit or publication.

### Verification commands

`dotnet --list-sdks`; compare primary-source evidence and each dependency decision. No build exists yet; do not claim one passed.

Documentation-only changes do not need invented application-test results.

## Expected deliverables

- Update/create `docs/RESEARCH.md`.
- Update/create `docs/adr/ADR-001.md`.
- Update/create `docs/implementation/evidence/TASK-001.md`.

Evidence is stored in the documentation listed above. Additional single-purpose companion files are permitted only within this scope; report the actual list on completion.

## Progress tracking

Update [PROGRESS](../PROGRESS.md) row TASK-001: Not Started -> In Progress -> Completed only when required evidence passes, otherwise Blocked with the missing tool/decision/infrastructure and next action. Record start/completion dates, verification commands/results, issues, blocker and ADR references. Do not mark planning document creation as completed implementation. Do not create runtime checkpoints or automatically proceed to an unrelated task.

