# TASK-042: Verify v1 acceptance and finalize operator documentation

Milestone: M7. Relative effort: M; not a calendar estimate. Status: Not Started.

## Objective

Owner receives a traceable release candidate report matching actual support, behavior and evidence; no publication occurs.

## Context

This is one increment in the proposed [master plan](../PLAN.md). Read [architecture](../../ARCHITECTURE.md), [contracts](../../CONTRACTS.md), [security](../../SECURITY.md), [support matrix](../../SUPPORT-MATRIX.md) and [research](../../RESEARCH.md) before implementation. Only this task is authorized when selected; the whole v1 scope is not automatically enabled.

## Related requirements

[R01](../../REQUIREMENTS.md), [R31](../../REQUIREMENTS.md), [R32](../../REQUIREMENTS.md), [R33](../../REQUIREMENTS.md), [R35](../../REQUIREMENTS.md), [R36](../../REQUIREMENTS.md), [R39](../../REQUIREMENTS.md), [R46](../../REQUIREMENTS.md), [R47](../../REQUIREMENTS.md), [R48](../../REQUIREMENTS.md), [R49](../../REQUIREMENTS.md), [R50](../../REQUIREMENTS.md), [R52](../../REQUIREMENTS.md), [R53](../../REQUIREMENTS.md). Their full subclauses apply, including security and version1 exclusions.

## Dependencies

[TASK-037](TASK-037.md), [TASK-038](TASK-038.md), [TASK-039](TASK-039.md), [TASK-041](TASK-041.md)

Dependencies must be Completed with evidence. Planning package approval is a prerequisite for all work. Apply [ADR-001](../../adr/ADR-001.md) platform/style resolution, [ADR-007](../../adr/ADR-007.md) contracts, and the feature ADRs indexed in [PLAN](../PLAN.md). Investigation decisions must be accepted before dependent production code; approve the investigation itself without pre-approving its outcome. Unresolved gates are in [RISKS](../../RISKS.md).

## Scope

Review all18 risks, ADR dispositions, residual limitations and future exclusions. Do not mark tasks complete from prose coverage.

## Out of scope

No product implementation, scaffolding, dependency installation or publication in this documentation/research task. No access to client/production data. Do not silently change mandatory requirements to make tests pass.

## Functional requirements

- Owner receives a traceable release candidate report matching actual support, behavior and evidence; no publication occurs.
- The exact scenario assertions under Required tests are the observable contract; failure must be explicit and actionable.
- Preserve the independently executable operation boundaries; no hidden source access during generation.

## Technical requirements

Follow approved net11.0/C#15/Runtime Async settings and existing naming/formatting. Use typed immutable public models, exact numeric domains, ordinal ordering where specified, cancellation for I/O/long work, and finite resource limits. Dependencies remain centrally pinned and audited. New SQL behavior is verified against real isolated supported engines.

### Interfaces

Consumes the immutable models/operation contracts from CONTRACTS and completed dependency tasks; modifies only the named feature's responsibilities. Record any new public signature in CONTRACTS before its first consumer. Do not add an interface solely to wrap a library.

## Security considerations

Apply SECURITY threat controls before any risky operation. Synthetic fixtures only; no source rows/keys/credentials in outputs or raw database exception messages. Quote identifiers, parameterize values and reject unknown executable constructs. Online work requires isolated authorized environments and distinct principals; never adopt an existing database or delete an incomplete one. Decline unsafe/unsupported required input before creation where its condition is knowable.

## Implementation guidance

Review all18 risks, ADR dispositions, residual limitations and future exclusions. Do not mark tasks complete from prose coverage. Rewrite README capabilities from verified evidence only. No product code, auto publish or silent change to agreed scope; unresolved mandatory requirements require owner resolution before v1 acceptance.

Use only the deliverable files listed below and narrowly necessary companion immutable models/fixtures. If this becomes more than one independently reviewable feature or requires a new dependency/architectural exception, split/specify it before implementation. No speculative skeletons for subsequent tasks.

## Required tests

- [ ] **T042.TraceabilityAudit**: every mandatory subclause maps to passing task acceptance; links/deps/status/evidence coherent and DAG acyclic.
- [ ] **T042.OperatorWalkthrough**: permission/TLS/credential/input/artifact review/create-only/failure cleanup/script workflows reproducible from docs.
- [ ] **T042.ReleaseTruth**: untested platform/feature/unknown security/license/outcome reported as blocker, never advertised as supported.

For documentation evidence, these are review checks rather than executable-test claims.

## Acceptance criteria

- [ ] every mandatory subclause maps to passing task acceptance; links/deps/status/evidence coherent and DAG acyclic; record the observed evidence.
- [ ] permission/TLS/credential/input/artifact review/create-only/failure cleanup/script workflows reproducible from docs; record the observed evidence.
- [ ] untested platform/feature/unknown security/license/outcome reported as blocker, never advertised as supported; record the observed evidence.

## Definition of done

- [ ] All acceptance criteria below and the relevant tests pass; skipped/unavailable prerequisites are recorded as blockers, not passes.
- [ ] The previously implemented release candidate passes the full existing quality workflow; no artificial tests are created for prose edits.
- [ ] Update contracts/support matrix/ADR when this task's approved boundary changes; preserve original source idea/style/license.
- [ ] Record exact commands, outcomes, environment and limitations in PROGRESS; no unrelated task, install, commit or publication.

### Verification commands

Run the complete local quality scripts from task039, link/dependency/traceability review and operator walkthrough; required results are all green with no unresolved mandatory gate.

Documentation-only changes do not need invented application-test results.

## Expected deliverables

- Create/modify `README.md`.
- Create/modify `AGENTS.md`.
- Update/create `docs/REQUIREMENTS.md`.
- Update/create `docs/ARCHITECTURE.md`.
- Update/create `docs/SECURITY.md`.
- Update/create `docs/ROADMAP.md`.
- Update/create `docs/implementation/REVIEW.md`.
- Update/create `docs/implementation/PROGRESS.md`.

Evidence is stored in the documentation listed above. Additional single-purpose companion files are permitted only within this scope; report the actual list on completion.

## Progress tracking

Update [PROGRESS](../PROGRESS.md) row TASK-042: Not Started -> In Progress -> Completed only when required evidence passes, otherwise Blocked with the missing tool/decision/infrastructure and next action. Record start/completion dates, verification commands/results, issues, blocker and ADR references. Do not mark planning document creation as completed implementation. Do not create runtime checkpoints or automatically proceed to an unrelated task.

