# MASTER PROMPT — Synthetic Database Generator: Architecture and Implementation Planning

## 1. Your role

Act as a senior .NET software architect, database engineer, security engineer and technical project planner.

Your assignment is to design and produce a comprehensive, actionable implementation plan for a new open-source software project.

The implementation plan must be suitable for incremental execution by Codex or other AI coding agents across multiple independent sessions.

You are responsible for evaluating technical alternatives, identifying risks, selecting appropriate technologies, defining architectural boundaries and decomposing the implementation into small, independently verifiable tasks.

**This assignment is exclusively a planning assignment. Do not start implementing application code.**

The implementation plan must be reviewed and approved by the project owner before implementation begins.

---

## 2. Project vision

Working project name: SyntheticDb.

The project is a generic, extensible database schema extraction and synthetic data generation tool.

Its primary purpose is to allow developers and AI coding agents to develop, test, optimize and debug applications without exposing confidential client database records.

The tool must be independent of any specific business domain or application.

It must be capable of:

1. Extracting an application-ready database schema.
2. Collecting privacy-preserving statistical information about the source database.
3. Automatically proposing synthetic data generation rules.
4. Allowing developers to customize those rules.
5. Generating realistic, reproducible synthetic records.
6. Preserving relational integrity and database constraints.
7. Creating and populating a new development database.
8. Alternatively, producing portable SQL deployment scripts.
9. Validating the generated database.
10. Producing structured diagnostic and security reports.

Security, correctness, maintainability and extensibility are fundamental project objectives.

The tool must never be designed around a specific client's database.

---

## 3. Decision hierarchy

Apply the following priority order when making architectural decisions:

1. Mandatory security and privacy requirements.
2. Agreed functional requirements.
3. Agreed version 1 scope.
4. Data integrity and correctness.
5. Engineering and quality principles.
6. Performance and resource efficiency.
7. Implementation convenience.

Do not silently remove, weaken or reinterpret an agreed requirement.

If requirements conflict or cannot be implemented reliably:

- Identify the conflict explicitly.
- Explain the technical reasons.
- Evaluate alternative solutions.
- Recommend an appropriate resolution.
- Document assumptions.
- Identify decisions requiring project owner approval.

Do not introduce unnecessary complexity merely to satisfy hypothetical future requirements.

---

## 4. Technology platform

### 4.1 Mandatory technologies

- C#.
- .NET 11.
- Target framework `net11.0`.
- Enable the new .NET Runtime Async feature.
- Use the appropriate C# language version supported by .NET 11.
- Enable nullable reference types globally.

Verify the correct SDK configuration and current support status of Runtime Async against official Microsoft documentation.

The expected Runtime Async configuration is:

```xml
<Features>runtime-async=on</Features>
```

Verify this configuration rather than assuming it is correct for the selected SDK.

Document any experimental or preview feature limitations.

Pin the selected SDK version using `global.json`.

### 4.2 C# language features

Use modern C# features where they improve clarity, correctness or maintainability.

Use union types only when they provide a meaningful modeling advantage.

Potential appropriate uses include:

- Mutually exclusive result types.
- Alternative generation rule representations.
- Explicitly modeled operation outcomes.

Do not use union types merely because they are available.

Do not introduce unnecessary asynchronous methods.

Use asynchronous programming primarily for I/O-bound operations, database access and streaming where appropriate.

### 4.3 Supported application platforms

Target cross-platform execution:

- Windows.
- Linux.
- macOS.

Verify dependency compatibility on each platform.

Do not claim platform support that cannot be validated.

---

## 5. Engineering principles

The project must follow:

- Clean Code.
- SOLID.
- KISS.
- YAGNI.
- DRY.
- Separation of concerns.
- Composition over inheritance where appropriate.
- Explicit and well-defined responsibilities.
- Dependency inversion where it provides architectural value.
- Testability.
- Defensive programming at trust boundaries.

Avoid:

- Premature abstractions.
- Unnecessary interfaces.
- Excessive factories.
- Unnecessary design patterns.
- Large multipurpose classes.
- Hidden mutable global state.
- Service locator patterns.
- Unnecessary framework dependencies.
- Speculative infrastructure for future features.
- Generic abstractions that conceal meaningful database-provider differences.

Architectural complexity must be justified by actual requirements.

Prefer a straightforward implementation over an elegant but unnecessarily complicated one.

---

## 6. Application architecture

### 6.1 Version 1 application interfaces

Implement:

- Reusable .NET class libraries.
- A command-line interface.

The CLI must be a thin presentation and orchestration layer.

Core functionality must remain independent of the CLI.

Do not implement:

- Desktop UI.
- Web UI.
- MCP server.
- Hosted service.
- Integrated AI assistant.

The architecture must allow additional interfaces to be introduced later.

### 6.2 Database provider architecture

The project must support multiple database providers architecturally.

Version 1 implements Microsoft SQL Server only.

Officially supported database versions:

- SQL Server 2022.
- SQL Server 2025.

Potential future providers include:

- PostgreSQL.
- MySQL.
- Azure SQL Database.
- Azure SQL Managed Instance.
- Additional SQL Server versions.

Keep provider-specific dependencies and functionality outside the provider-independent generation engine.

Define provider capability detection.

Do not create empty or speculative implementations of future providers.

The abstraction must accommodate meaningful differences between database engines rather than attempting to hide every provider-specific feature.

Cross-database-engine schema translation and database migration are not version 1 requirements.

### 6.3 Component responsibilities

Evaluate appropriate component and project boundaries for:

- Core domain models.
- Schema extraction.
- Schema serialization.
- Statistical profiling.
- Security analysis.
- Generation configuration.
- Generation strategy resolution.
- Declarative expression evaluation.
- Dependency analysis.
- Generation planning.
- Synthetic record generation.
- Output providers.
- Database deployment.
- Database validation.
- Transaction management.
- Diagnostics and observability.
- CLI.
- Automated testing.

These are responsibility areas, not mandatory individual projects.

Determine the appropriate solution structure without unnecessary project fragmentation.

---

## 7. Decoupled operational workflow

Schema extraction and synthetic data generation must be independent operations.

The source database must not be required after extraction and profiling have completed.

The conceptual workflow is:

1. Extract database schema.
2. Perform privacy-preserving statistical profiling.
3. Persist independent schema and profiling artifacts.
4. Automatically propose generation configuration.
5. Allow developer review and modification.
6. Perform preflight validation.
7. Generate synthetic records.
8. Deploy records through the selected output provider.
9. Validate the result.
10. Produce diagnostic reports.

The CLI may provide convenience commands that orchestrate multiple operations.

However, these commands must reuse independently executable underlying functionality.

Possible commands include:

```text
syntheticdb extract
syntheticdb profile
syntheticdb configure
syntheticdb validate
syntheticdb generate
syntheticdb build
```

These names are illustrative.

Design and document the final CLI contract during architecture planning.

---

## 8. Application-ready schema extraction

Version 1 must support application-ready schema extraction.

The extraction scope must include, where supported and permitted by security requirements:

- Schemas.
- Tables.
- Columns.
- Native database data types.
- Column lengths.
- Numerical precision and scale.
- Nullability.
- Primary keys.
- Foreign keys.
- Composite keys.
- Unique constraints.
- Check constraints.
- Default constraints.
- Computed columns.
- Identity columns.
- Indexes.
- Filtered indexes.
- Sequences.
- Views.
- Stored procedures.
- Functions.
- Triggers.
- User-defined data types.
- Synonyms.
- Relevant database settings.

Evaluate additional SQL Server features required for application-ready reproduction.

Produce an explicit feature support matrix.

Do not imply universal SQL Server feature support.

Unsupported required features must result in explicit validation failures rather than silently producing incomplete databases.

Security-sensitive infrastructure objects must be excluded or blocked according to documented security rules.

Examples include:

- Database credentials.
- Login information.
- Database users and permissions that could expose production access.
- Linked server configurations.
- External data source credentials.
- Production infrastructure connections.

Application-required security objects and permission-dependent behavior must be evaluated carefully and documented.

### 8.1 Schema representations

Maintain two distinct schema representations:

1. A provider-independent structured schema model used by the generation engine.
2. A provider-specific native schema artifact used to recreate the database.

The structured model should contain logical information required for generation, including:

- Tables.
- Columns.
- Logical types.
- Relationships.
- Constraints.
- Provider capabilities.

The native artifact must preserve provider-specific information necessary for deployment.

Potential artifact names:

```text
schema.json
schema.sql
```

Evaluate whether additional native artifacts are necessary.

The extraction mechanism must not retrieve application records.

Document minimum required metadata permissions.

---

## 9. Statistical profiling

### 9.1 General requirements

Statistical profiling is enabled by default in version 1.

It must be:

- Configurable.
- Independently executable.
- Independently disableable.
- Separate from schema extraction.
- Executed locally against the authorized source database.
- Read-only.
- Subject to cancellation and query timeouts.
- Subject to configurable table and column exclusions.

Use separate permission requirements for schema extraction and profiling.

Do not require metadata extraction accounts to have application record access.

Profiling must not modify source data or schema.

### 9.2 Privacy-first profiling

Version 1 implements privacy-first statistical profiling only.

Supported statistical information should include:

- Table row counts.
- NULL percentages.
- Distinct value counts.
- String length distributions.
- Relationship cardinalities.
- Coarsened numerical histograms.
- Coarsened date histograms.

Do not export:

- Individual source records.
- Sample records.
- Actual source string values.
- Actual categorical values.
- Exact source minimum or maximum values.
- Most frequent original values.
- Original primary or foreign key values.
- Sensitive SQL parameter values.

Database-side aggregation may process original values internally, but original records and raw values must not be transferred into generation artifacts.

Evaluate the safest practical implementation for each supported statistic.

### 9.3 Privacy protections

Implement:

- Configurable minimum population thresholds.
- Small-population suppression.
- Appropriate histogram bucket suppression and coarsening.
- Database, table and column exclusions.
- Protection against disclosure through low-cardinality statistics.
- Redaction of profiling errors.
- Clear documentation of residual disclosure risks.

Evaluate whether combinations of otherwise permitted statistics can disclose individual values.

Do not claim that aggregate statistics are automatically anonymous.

Profiling artifacts must be treated as potentially confidential.

Produce a separate versioned profiling artifact, such as:

```text
profile.json
```

Comprehensive profiling, unrestricted statistics and configurable privacy levels are outside version 1 scope.

---

## 10. Hybrid synthetic data generation

Version 1 must implement a hybrid generation strategy.

The tool must automatically propose generation rules based on:

- Database data types.
- Column names.
- Column semantics.
- Nullability.
- Length restrictions.
- Numerical precision and scale.
- Check constraints.
- Unique constraints.
- Relationships.
- Available privacy-preserving statistical information.

The proposed configuration must be editable by developers.

Explicit developer configuration takes precedence over automatic inference, subject to mandatory constraints and security requirements.

Automatic inference must not require AI.

Semantic inference is heuristic and must not be presented as guaranteed business understanding.

When a generation rule cannot be resolved safely, report the issue and require explicit configuration.

### 10.1 Built-in generators

Evaluate and implement appropriate generators for supported logical and native data types.

Potential generator categories include:

- Strings.
- Integers.
- Decimals.
- Floating-point values.
- Boolean values.
- Dates and times.
- GUIDs.
- Binary values.
- Names.
- Addresses.
- Email addresses.
- Telephone numbers.
- Company names.
- Currency amounts.
- Foreign keys.
- Nullable values.
- Explicit values.
- Calculated values.

Generated values must respect the target database constraints.

Support configurable locales where appropriate.

Avoid generating contact information or identifiers that unnecessarily correspond to real individuals or operational external systems.

Define a comprehensive generator support matrix.

### 10.2 Extensibility

The architecture must accommodate future custom C# generators.

Version 1 implements:

- Built-in generators.
- Declarative generation rules.
- Appropriate generator extension contracts.

Do not implement:

- Dynamic assembly loading.
- Third-party plugin discovery.
- Plugin package management.
- Arbitrary custom C# execution.

Avoid creating unused plugin infrastructure.

---

## 11. Declarative expression language

Use a restricted expression language for declarative calculations and conditional generation.

The generation configuration remains JSON-based.

Do not require developers to represent calculations as verbose JSON expression trees.

Illustrative configuration:

```json
{
  "TotalAmount": {
    "expression": "Round(Quantity * UnitPrice, 2)"
  },
  "EndDate": {
    "expression": "IsActive ? null : AddDays(StartDate, 365)"
  }
}
```

The expression syntax is illustrative and must be finalized during architectural planning.

Support appropriate capabilities for:

- Arithmetic.
- Comparisons.
- Logical operators.
- Conditional expressions.
- References to columns within the current record.
- Date operations.
- String operations.
- NULL handling.
- Explicit type conversions.
- Whitelisted deterministic functions.

Implement:

- Expression syntax validation.
- Type validation.
- Dependency analysis.
- Circular expression detection.
- Bounded evaluation complexity.
- Actionable diagnostics.

The expression language must never allow:

- Arbitrary C# execution.
- Reflection.
- Arbitrary method invocation.
- Filesystem access.
- Network access.
- Database queries.
- Assembly loading.
- Access to production records.

Evaluate established expression libraries before considering a custom implementation.

Assess security, licensing, maintainability, performance and .NET 11 compatibility.

Do not implement a general-purpose scripting language.

---

## 12. Data volume configuration

Support three generation volume modes in version 1:

### Fixed

Explicit record counts.

### Proportional

A configurable percentage of source database volume.

### Full scale

Approximately the same number of records as the source database.

Support:

- Global defaults.
- Per-table overrides.
- Zero-row tables.
- Fixed generation without profiling information.
- Dependency-aware record count validation.

Do not blindly scale every table by the same percentage when doing so would violate relational constraints.

Identify incompatible record counts before database creation.

Evaluate how to handle unavailable or suppressed profiling statistics.

Document deterministic rounding rules and record count resolution behavior.

---

## 13. Reference data and explicit records

Version 1 must support developer-defined explicit records.

This is necessary for:

- Lookup tables.
- Fixed identifiers.
- Enumerations.
- Application-specific reference data.
- Predefined debugging scenarios.

Illustrative configuration:

```json
{
  "tables": {
    "dbo.OrderStatuses": {
      "generationMode": "Explicit",
      "records": [
        {
          "Id": 1,
          "Name": "Pending"
        },
        {
          "Id": 2,
          "Name": "Confirmed"
        }
      ]
    }
  }
}
```

Explicit records must participate in normal:

- Configuration validation.
- Dependency analysis.
- Constraint validation.
- Generation planning.
- Output processing.

Never automatically copy lookup or reference tables from the source database.

The developer is responsible for ensuring explicitly provided values are authorized.

Do not implement standardized public reference data providers in version 1.

---

## 14. Selective data generation

Version 1 must recreate the complete supported application-ready schema.

Allow developers to select which tables receive generated records.

Unselected tables must remain empty but retain their schema definitions.

Validate:

- Required foreign key relationships.
- Mandatory dependencies.
- Explicit reference data requirements.
- Compatibility between selected tables and zero-row tables.

Do not automatically populate excluded tables without a documented and approved configuration behavior.

Selective business-schema extraction and column removal are future capabilities.

This restriction does not prevent mandatory security-related exclusions during extraction.

---

## 15. Comprehensive relational integrity

Version 1 must support comprehensive relational dependency handling.

Include:

- Standard primary keys.
- Composite primary keys.
- Standard foreign keys.
- Composite foreign keys.
- Foreign keys referencing alternate unique keys.
- One-to-one relationships.
- One-to-many relationships.
- Many-to-many relationships.
- Self-referencing tables.
- Circular dependencies.
- Multiple dependency cycles.
- Multiple relationships between the same tables.
- Nullable foreign keys.
- Unique foreign keys.

Evaluate suitable algorithms and strategies, including:

- Dependency graphs.
- Topological sorting.
- Strongly connected components.
- Deterministic key allocation.
- Multi-phase generation.
- Multi-phase insertion.
- Deferred foreign key creation.
- Controlled constraint suspension when strictly necessary.

These algorithms are candidates, not prescribed implementation details.

SQL Server does not provide general deferrable foreign key constraints. Account for this limitation.

Temporary constraint manipulation must occur only within a newly created, authorized destination database.

All required constraints must be enabled and trusted after successful generation.

Final referential integrity validation is mandatory.

Account for foreign key tracking at large data volumes without requiring all generated records to remain in memory.

---

## 16. Constraint handling and strict validation

Version 1 implements strict validation.

Unsupported required database features, unresolved generation constraints and invalid configurations must block execution.

Perform mandatory preflight validation before database creation.

Validate:

- Schema compatibility.
- Database provider compatibility.
- Artifact versions.
- Artifact fingerprints.
- Generation configuration.
- Supported data types.
- Generation rules.
- Expression dependencies.
- Relational dependencies.
- Record count compatibility.
- Required constraints.
- External dependencies.
- Security findings.
- Output configuration.
- Destination authorization.

Evaluate support for:

- Check constraints.
- Computed columns.
- Default values.
- Identity columns.
- Sequences.
- Filtered unique indexes.
- Triggers.
- Temporal tables.
- Spatial data.
- Encrypted columns.
- User-defined types.
- Database functions used by constraints.
- Other SQL Server-specific features.

Classify supported and unsupported features explicitly.

A configuration may resolve a generation constraint but must not bypass mandatory security or integrity requirements.

Preflight validation cannot guarantee detection of every runtime failure.

Perform final validation before declaring success.

Do not implement configurable warning or error severity policies in version 1.

---

## 17. Output provider architecture

Separate synthetic record generation from output persistence.

Version 1 must implement two output providers.

### 17.1 Direct SQL Server population

This is the default output provider.

Support:

- Destination database creation.
- Native schema deployment.
- Efficient data insertion.
- Configurable batch sizes.
- Streaming.
- Asynchronous I/O.
- Cancellation.
- Transactional behavior.
- Final database validation.

Evaluate `SqlBulkCopy` and appropriate alternatives.

Preserve required identity values and ensure constraints and trigger behavior are handled correctly.

### 17.2 SQL script generation

Support portable SQL deployment artifacts containing:

- Schema creation.
- Generated synthetic data.
- Required dependency ordering.
- Necessary deployment validation.
- Appropriate transaction management.
- Destination safety checks.

Evaluate file segmentation for large datasets.

Avoid loading entire generated SQL scripts into memory.

SQL script generation must use the same underlying generation rules as direct population.

Document which safety guarantees can and cannot be enforced when scripts are subsequently modified or executed externally.

### 17.3 Future outputs

Potential future providers include:

- CSV.
- JSON.
- Additional native database formats.
- Additional database engines.

Do not implement these in version 1.

---

## 18. Destination database lifecycle

Version 1 uses a create-only lifecycle.

The destination database must not exist before generation begins.

The tool must refuse to populate, overwrite, replace or regenerate an existing database.

Do not implement:

- Database replacement.
- Database dropping as a general operation.
- Table regeneration.
- Incremental generation.
- Appending records to existing databases.
- Updating existing records.
- Unrestricted force options.

Mandatory safeguards:

- Separate source and destination connections.
- Separate source and destination credentials.
- Source connections must have no write permissions.
- Explicitly authorized destination environments.
- Destination identity validation.
- Refusal to operate against the source database as destination.
- Refusal to operate against existing destination databases.
- Dry-run support.
- No unrestricted safety bypass.

Consider connection aliases, DNS aliases, server identity, race conditions and concurrent database creation when designing destination validation.

Do not rely exclusively on comparing connection strings.

Evaluate a database-level ownership or provenance marker for databases created by the tool.

Such a marker must never be treated as sufficient authorization for destructive operations.

---

## 19. Failure handling and rollback

Version 1 implements fail-fast execution with rollback.

Requirements:

- Stop on unrecoverable errors.
- Roll back transactional operations.
- Support cooperative cancellation.
- Dispose resources correctly.
- Produce structured diagnostics.
- Report rollback status.
- Never report an incomplete database as successfully generated.
- Keep transaction management separate from generation logic.

The long-term architectural direction includes checkpoint-based execution and resumable generation.

Do not implement persistent checkpoints or resume functionality in version 1.

### 19.1 Mandatory architectural analysis

Evaluate the tension between:

- Full-scale data generation.
- Transactional rollback.
- SQL Server transaction log growth.
- Bounded application memory.
- Database creation semantics.
- Large-volume bulk insertion.
- Create-only destination restrictions.

SQL Server database creation cannot be included in the same transaction as the entire generation operation.

Define safe handling of a database newly created during a failed or cancelled execution.

Explicitly distinguish:

- Databases existing before execution.
- Databases created by the current execution.
- Successfully completed databases.
- Incomplete databases.

Do not silently introduce automatic database deletion or destructive cleanup behavior.

If cleanup requires an exception to the create-only policy, present the proposed behavior for explicit approval.

---

## 20. Performance and resource management

Version 1 uses sequential, dependency-aware streaming.

Support:

- Streaming record generation.
- Configurable batch sizes.
- Bounded application memory.
- Bounded foreign key tracking strategies.
- Asynchronous database I/O.
- Cooperative cancellation.
- Progress reporting.
- Throughput metrics.
- Efficient resource disposal.

Do not retain the entire generated dataset in memory.

Evaluate strategies for:

- Deterministic key preallocation.
- Efficient unique value tracking.
- Large relationship populations.
- Composite key tracking.
- Temporary storage when necessary.
- SQL Server transaction log consumption.
- Large SQL output files.

Distinguish bounded application memory from bounded database resource consumption.

Define performance test scenarios and measurable resource expectations.

Do not invent unsupported performance guarantees.

### 20.1 Future concurrency

The architecture should permit future:

- Parallel processing of independent tables.
- Parallel record generation.
- Bounded producer-consumer pipelines.
- Configurable concurrency.
- Resource throttling.
- Backpressure.

Do not implement parallel execution or unused concurrency infrastructure in version 1.

---

## 21. Deterministic generation

Version 1 uses independent deterministic table seeds.

Requirements:

- Configurable global seed.
- Independent table seeds.
- Stable derivation from global seed and schema-qualified table identifiers.
- Documented seed derivation algorithm.
- No process-specific hash codes.
- Stable ordering where generation depends on ordering.
- Reproducibility across executions with identical inputs and generator versions.
- Independence from batch sizes.
- Property-based reproducibility tests.

Account for:

- Generator library versions.
- Locale changes.
- Time-dependent defaults.
- Database-generated values.
- Sequence values.
- Identity values.
- Relationship populations.
- Constraint resolution.
- Explicit record ordering.

Define the precise boundary of the reproducibility guarantee.

Distinguish deterministic logical synthetic values from physical database state and externally generated values.

Changing a related table's population may legitimately affect dependent records.

Record-level and column-level independent random streams are future enhancements.

Do not implement hierarchical deterministic generation in version 1.

---

## 22. Artifact management

Version 1 uses independent artifacts rather than mandatory project workspaces.

Potential artifacts include:

```text
schema.json
schema.sql
profile.json
generation.json
extraction-report.json
security-report.json
preflight-report.json
generation-report.json
```

Determine the final artifact names, structures and responsibilities.

Support:

- Explicit CLI input and output paths.
- Versioned artifact formats.
- Provider identification.
- Schema fingerprints.
- Artifact compatibility validation.
- JSON Schema definitions.
- Stable serialization behavior.
- Meaningful validation errors.

Artifacts must not contain connection credentials.

Design serialization independently from directory organization.

Raw schema and profiling artifacts must be treated as confidential until reviewed.

Do not automatically commit artifacts to source control.

Future evolution:

1. Structured project workspaces.
2. Central manifests.
3. Portable project archives.
4. Import and export capabilities.

Do not implement workspaces or archive management in version 1.

---

## 23. Database authentication

Version 1 uses standard database connection strings.

Support separate source and destination connection strings.

Support standard SQL Server authentication mechanisms available through the selected database driver, subject to platform compatibility.

Mandatory requirements:

- Encrypted connections by default.
- Certificate validation by default.
- No silent fallback to insecure connections.
- No persistence of connection credentials in generated artifacts.
- No logging of complete connection strings.
- Password and token redaction.
- Minimum required permission documentation.
- No automatic fallback to privileged accounts.

Document the risks of passing connection strings containing passwords through CLI arguments.

Evaluate a minimal safe input mechanism without implementing a complete credential management subsystem.

Production credentials must remain outside AI-accessible workspaces and processes.

Dedicated credential resolution, external vaults and enterprise secret management integration are future enhancements.

---

## 24. Security architecture

Security is a primary project requirement, not an optional feature.

Produce a dedicated threat model and security architecture document.

Identify trust boundaries between:

- Source database.
- Source credentials.
- Schema extraction.
- Statistical profiling.
- Local artifacts.
- Generation engine.
- Declarative expressions.
- Destination database.
- CLI.
- External AI coding agents.

Apply the principle of least privilege.

The source database must remain read-only from the tool's perspective.

The source database must never receive generated data.

The generation engine must not require source database access.

The tool must not export individual original records.

The tool must not transmit database information to external services.

No telemetry or automatic data uploads.

Evaluate:

- Credential exposure.
- Accidental production writes.
- Sensitive metadata disclosure.
- Statistical inference attacks.
- SQL injection.
- Identifier quoting.
- Unsafe generated SQL.
- Malicious configuration files.
- Artifact tampering.
- Expression evaluation abuse.
- Resource exhaustion.
- Unsafe database object definitions.
- External database dependencies.
- Supply-chain risks.

Security requirements must not rely solely on developer prompts, documentation or AI instructions.

Document required operational controls, including destination environment isolation and restrictions on external network access.

Do not claim that the application alone can guarantee complete confidentiality.

---

## 25. Automatic schema security analysis

Version 1 implements automatic security analysis of extracted SQL definitions.

Use an appropriate SQL parser rather than relying exclusively on regular expressions.

Detect potentially sensitive or dangerous constructs, including:

- Hardcoded credentials.
- Potential secrets.
- Sensitive literals.
- Email addresses.
- URLs.
- Production server references.
- Cross-database references.
- Linked server references.
- External data sources.
- External execution mechanisms.
- Potentially dangerous executable SQL.
- Dynamic SQL requiring additional scrutiny.
- Encrypted definitions.
- Definitions that cannot be inspected.
- Unresolved external dependencies.

Produce structured security findings.

Mandatory security validation must occur before deployment.

Unresolved blocking security findings must prevent execution.

Security reports should identify affected objects and remediation requirements without unnecessarily reproducing confidential values.

Do not automatically rewrite business logic.

Do not implement automatic schema sanitization or replacement suggestions in version 1.

Document the limits of static analysis.

Static analysis does not replace manual review, least privilege or network isolation.

---

## 26. AI independence

Version 1 must be entirely independent of AI services.

Do not include:

- AI SDKs.
- LLM API calls.
- Integrated AI assistants.
- Automatic external schema analysis.
- MCP servers.
- External telemetry.

The tool should be AI-friendly rather than AI-dependent.

Provide:

- Machine-readable configurations.
- Machine-readable diagnostics.
- Documented artifact formats.
- JSON Schema definitions.
- Predictable command behavior.
- Noninteractive CLI execution.
- Stable exit codes.
- Reproducible generation.
- Clear documentation.

External AI coding agents may consume authorized and reviewed artifacts.

Do not assume that schema, profiling or diagnostic artifacts are safe to share with external AI systems.

---

## 27. Logging and local observability

Version 1 implements structured local observability.

Use `Microsoft.Extensions.Logging` abstractions or justify an appropriate alternative.

Support:

- Configurable log levels.
- Human-readable console output.
- Machine-readable JSON diagnostic reports.
- Stable diagnostic codes.
- Execution phase reporting.
- Progress reporting.
- Execution duration.
- Throughput metrics.
- Failure status.
- Cancellation status.
- Rollback status.

Separate diagnostic generation from presentation.

Do not log:

- Original source records.
- Credentials.
- Tokens.
- Sensitive connection strings.
- Sensitive SQL parameters.
- Confidential literal values.
- Unredacted database errors containing sensitive information.

Evaluate database exception sanitization.

Structured reports must remain local unless deliberately exported by the developer.

Do not implement distributed tracing, OpenTelemetry exporters or external monitoring integrations in version 1.

---

## 28. Dependency management

Apply pragmatic dependency management.

Prefer native .NET functionality when sufficient.

Use established libraries when they solve substantial technical problems.

Do not reinvent complex existing technology without justification.

Potential dependency candidates include:

- Microsoft.Data.SqlClient.
- Microsoft.SqlServer.SqlManagementObjects.
- Microsoft.SqlServer.DacFx.
- Microsoft.SqlServer.TransactSql.ScriptDom.
- Bogus.
- System.CommandLine.
- NCalc or another restricted expression evaluator.
- Microsoft.Extensions.DependencyInjection.
- Microsoft.Extensions.Logging.
- System.Text.Json.
- xUnit.
- FsCheck.
- Testcontainers for .NET.
- BenchmarkDotNet.
- Coverlet.

These are candidates, not approved dependencies.

Evaluate each selected dependency for:

- Technical suitability.
- .NET 11 compatibility.
- Cross-platform compatibility.
- Security.
- Maintenance status.
- Performance.
- Direct and transitive dependencies.
- Licensing.
- Replacement complexity.

Use centralized NuGet package management through `Directory.Packages.props`.

Use explicit dependency versions and appropriate reproducible restore mechanisms.

Enable dependency vulnerability auditing.

Document significant dependency decisions.

Avoid unnecessary wrapper abstractions around third-party libraries.

---

## 29. Open-source licensing

The project is intended to become open-source software.

The specific project license has not yet been selected.

Do not select a license or create a final license file without project owner approval.

Prefer permissively licensed dependencies where technically appropriate.

Evaluate:

- MIT.
- BSD.
- Apache 2.0.
- Other compatible open-source licenses.

Document direct and transitive dependency obligations.

Flag:

- Strong copyleft obligations.
- Commercial licenses.
- Restrictive licenses.
- Paid runtime licensing.
- Dependencies incompatible with potential project licenses.

Do not automatically publish source code or packages.

Do not assume that eventual open-source distribution authorizes publication of client schemas, profiling artifacts or configurations.

---

## 30. Testing strategy

Use Test-Driven Development combined with property-based testing.

Apply the Red-Green-Refactor cycle wherever practical.

Every implementation task must include appropriate automated tests.

### 30.1 Unit tests

Cover:

- Domain models.
- Generators.
- Seed derivation.
- Configuration validation.
- Expression evaluation.
- Dependency analysis.
- Generation planning.
- Constraint analysis.
- Security validation.
- Artifact serialization.
- Diagnostic behavior.

### 30.2 Property-based tests

Verify important invariants, including:

- Primary key uniqueness.
- Foreign key validity.
- Composite key correctness.
- String length restrictions.
- Numerical precision and scale.
- NULL behavior.
- Deterministic generation.
- Dependency graph correctness.
- Circular dependency handling.
- Batch-size independence.
- Configuration validation.
- Privacy-preserving profiling behavior.
- Destination safety.
- Cancellation behavior.

### 30.3 Integration tests

Use disposable, isolated SQL Server environments.

Test against:

- SQL Server 2022.
- SQL Server 2025.

Evaluate Testcontainers and suitable alternatives.

Test actual database behavior rather than replacing database semantics with mocks.

Include:

- Schema extraction.
- Statistical profiling.
- Native schema deployment.
- Bulk insertion.
- Constraints.
- Triggers.
- Identity handling.
- Circular dependencies.
- Rollback.
- Destination creation.
- Database security boundaries.

### 30.4 End-to-end tests

Verify complete CLI workflows.

Include:

- Schema extraction.
- Profiling.
- Configuration generation.
- Preflight validation.
- Direct database generation.
- SQL script generation.
- Failure and cancellation scenarios.
- Artifact compatibility.
- Package installation and execution.

### 30.5 Security regression tests

Include synthetic canary values and other appropriate test techniques to verify that confidential source values are not exported or logged.

Verify that:

- Source databases are not modified.
- Existing destination databases are not modified.
- Unsafe schemas are rejected.
- Expressions cannot escape their permitted environment.
- Credentials are not persisted.
- Sensitive diagnostics are redacted.

Do not use actual client databases or client records for automated testing.

### 30.6 Performance tests

Evaluate:

- Generation throughput.
- Memory consumption.
- Large-volume generation.
- Foreign key tracking.
- SQL script output.
- Bulk insertion.
- Cancellation responsiveness.

Use reproducible synthetic datasets.

Prioritize meaningful coverage rather than arbitrary code coverage percentages.

---

## 31. Code quality and CI/CD

Implement comprehensive automated quality gates.

Requirements:

- Successful compilation.
- Nullable reference types.
- Compiler warnings treated as errors.
- Selected analyzer warnings treated as errors.
- Static code analysis.
- Formatting verification.
- Centralized `.editorconfig`.
- Unit tests.
- Property-based tests.
- Integration tests.
- End-to-end tests.
- Automated architecture dependency tests.
- Dependency vulnerability auditing.
- Secret scanning.
- NuGet package validation.

Avoid blanket warning suppressions.

Document justified exceptions.

Quality checks must be executable locally, independently of the CI/CD platform.

Evaluate suitable CI/CD automation without making the core quality workflow platform-dependent.

Do not implement advanced mutation testing, package signing or automated performance regression enforcement as mandatory version 1 features.

---

## 32. Packaging and distribution

Version 1 must support:

- CLI packaged as a .NET Global Tool.
- CLI packaged for local .NET Tool installation.
- Reusable class libraries distributed as NuGet packages.
- Semantic versioning.
- Centralized version management.
- Automated package creation.
- Package installation tests.
- Package execution tests.
- Compatibility with private NuGet feeds.

Evaluate package boundaries and public API exposure.

Do not automatically publish packages.

Self-contained executables and Docker distribution are future enhancements.

Docker or other container technologies may still be used for testing.

---

## 33. Future roadmap

Document, but do not implement, the following future capabilities:

- Additional database providers.
- Additional SQL Server versions.
- Azure database deployment models.
- Custom C# generators.
- Dynamic plugin loading.
- Standardized reference data providers.
- Comprehensive profiling.
- Configurable profiling privacy levels.
- Structured project workspaces.
- Portable project archives.
- Configurable validation policies.
- Selective schema extraction.
- Automatic schema sanitization.
- Controlled database replacement.
- Incremental database generation.
- Checkpoint-based execution.
- Resumable generation.
- Parallel generation.
- Producer-consumer pipelines.
- Hierarchical deterministic random streams.
- Dedicated credential management.
- External secret stores.
- Integrated AI assistance.
- MCP integration.
- Desktop or web interfaces.
- Additional output formats.
- Distributed tracing.
- External monitoring.
- Advanced quality gates.
- Additional distribution formats.

Design meaningful extension points where required by version 1 architecture.

Do not implement unused infrastructure solely to anticipate these features.

---

## 34. Required planning deliverables

Create the following planning documentation structure:

```text
/
├── AGENTS.md
├── README.md
└── docs/
    ├── REQUIREMENTS.md
    ├── ARCHITECTURE.md
    ├── SECURITY.md
    ├── ROADMAP.md
    ├── adr/
    │   ├── ADR-001.md
    │   └── ...
    └── implementation/
        ├── PLAN.md
        ├── PROGRESS.md
        └── tasks/
            ├── TASK-001.md
            ├── TASK-002.md
            └── ...
```

Additional planning documents may be created when justified.

Avoid unnecessary documentation duplication.

Define the authoritative location for each category of information.

### 34.1 AGENTS.md

Create persistent instructions for future AI coding agents.

Include:

- Project objectives.
- Mandatory engineering standards.
- Security requirements.
- Development workflow.
- TDD requirements.
- Task execution rules.
- Quality gates.
- Documentation responsibilities.
- Progress tracking requirements.
- Prohibited behaviors.
- Version 1 scope restrictions.

Future agents must be able to work without access to this original prompt or previous conversations.

### 34.2 README.md

Describe:

- Project purpose.
- Main capabilities.
- Security philosophy.
- Intended audience.
- Supported platforms.
- Supported databases.
- Project status.
- Documentation structure.

Do not represent unimplemented functionality as available.

### 34.3 REQUIREMENTS.md

Document:

- Functional requirements.
- Nonfunctional requirements.
- Security requirements.
- Compatibility requirements.
- Version 1 scope.
- Explicit exclusions.
- Requirements requiring clarification.

Assign stable requirement identifiers to support traceability.

### 34.4 ARCHITECTURE.md

Document:

- Architectural overview.
- Proposed solution structure.
- Component boundaries.
- Responsibilities.
- Dependency direction.
- Public API strategy.
- Provider architecture.
- Data flow.
- Artifact models.
- Transaction strategy.
- Generation architecture.
- Relationship resolution.
- Security boundaries.
- Error handling.
- Extensibility.
- Performance considerations.

Include Mermaid diagrams where they improve understanding.

### 34.5 SECURITY.md

Document:

- Threat model.
- Assets.
- Trust boundaries.
- Attack surfaces.
- Security requirements.
- Source permissions.
- Destination permissions.
- Credential handling.
- Artifact confidentiality.
- Statistical disclosure risks.
- SQL security analysis.
- Expression security.
- Logging redaction.
- Operational requirements.
- Residual risks.
- Security testing strategy.

Clearly distinguish application-enforced controls from infrastructure and operational controls.

### 34.6 ROADMAP.md

Document:

- Version 1 milestones.
- Version 1 exclusions.
- Future features.
- Known extension points.
- Significant architectural evolution paths.

### 34.7 Architecture Decision Records

Create ADRs for significant decisions.

Each ADR should include:

- Title.
- Status.
- Context.
- Considered alternatives.
- Decision.
- Rationale.
- Consequences.
- Trade-offs.
- Security implications where applicable.
- Related requirements.

Distinguish decisions established by this prompt from decisions proposed during planning.

Unapproved architectural proposals must not be presented as approved decisions.

---

## 35. Master implementation plan

Create:

```text
docs/implementation/PLAN.md
```

This file must summarize every implementation task.

Include:

- Task identifier.
- Task title.
- Short description.
- Milestone.
- Dependencies.
- Related requirement identifiers.
- Complexity or relative effort.
- Acceptance outcome.
- Link to the detailed task file.

Include the recommended execution order and dependency graph.

Use a minimal architectural foundation followed by incremental vertical slices.

Prefer early, testable end-to-end workflows over building complete horizontal layers before integration.

A possible progression is:

1. Minimal repository and testing foundation.
2. Basic schema extraction workflow.
3. Basic synthetic generation workflow.
4. Relational generation.
5. Statistical profiling.
6. Declarative rules.
7. Advanced relationships.
8. Application-ready schema support.
9. Security analysis.
10. Additional output providers.
11. Comprehensive validation.
12. Packaging and release readiness.

This progression is illustrative.

Determine the actual execution order based on technical dependencies and risk.

Security controls must be introduced before any implementation slice performs operations requiring those controls.

Do not defer essential security protections to a final milestone.

---

## 36. Individual implementation tasks

Create one detailed Markdown file per implementation task:

```text
docs/implementation/tasks/TASK-xxx.md
```

Each task must be:

- Small.
- Narrowly scoped.
- Self-contained.
- Independently understandable.
- Independently verifiable once dependencies are satisfied.
- Suitable for execution in a separate Codex session.
- Explicit about prerequisites.
- Explicit about expected deliverables.

Every task must leave the repository in a buildable and testable state.

Avoid vague tasks such as:

- Implement the generation engine.
- Implement database support.
- Implement security.
- Write all tests.

Decompose large capabilities into concrete increments.

Each task file must contain the following sections:

### Objective

Clearly state the expected outcome.

### Context

Provide the necessary architectural and requirement context.

### Related requirements

Reference stable requirement identifiers.

### Dependencies

Identify tasks and decisions that must be completed first.

### Scope

Define exactly what must be implemented.

### Out of scope

Define what must not be implemented.

### Functional requirements

List relevant expected behaviors.

### Technical requirements

Describe implementation constraints and applicable architecture.

### Security considerations

Describe relevant security obligations and failure conditions.

### Implementation guidance

Provide enough guidance for an independent coding agent without unnecessarily prescribing every line of code.

### Required tests

Specify relevant unit, property-based, integration, end-to-end and security tests.

### Acceptance criteria

Provide concrete, observable and verifiable conditions.

### Definition of done

Specify the required quality gates and completion checks.

### Expected deliverables

Identify expected source files, components, tests and documentation changes.

### Progress tracking

Specify the required update to PROGRESS.md.

Where appropriate, include explicit non-goals to prevent scope expansion.

---

## 37. Progress tracking

Create:

```text
docs/implementation/PROGRESS.md
```

This is the implementation status source of truth.

Use a consistent status model, such as:

- Not Started.
- In Progress.
- Blocked.
- Completed.

Track:

- Task identifier.
- Task title.
- Status.
- Dependencies.
- Start date.
- Completion date.
- Verification results.
- Outstanding issues.
- Blockers.
- Related decisions.

Provide a milestone-level summary.

Initialize all implementation tasks as Not Started.

Do not mark planning activities as completed implementation tasks.

Do not create runtime generation checkpoints as part of this document. This file tracks software development progress, not synthetic database generation execution.

Future coding agents must update this file after each task.

A task must not be marked Completed unless its required tests and acceptance criteria pass.

---

## 38. Implementation workflow for future coding agents

Document the following workflow in AGENTS.md:

1. Read the relevant repository documentation.
2. Read PROGRESS.md.
3. Select an eligible task.
4. Read its detailed task specification.
5. Verify dependencies.
6. Identify applicable architectural decisions.
7. Implement only the task's defined scope.
8. Apply TDD.
9. Execute relevant quality gates.
10. Verify acceptance criteria.
11. Update documentation where required.
12. Update PROGRESS.md.
13. Report implementation results and unresolved issues.

Do not proceed automatically to unrelated tasks.

Do not silently modify agreed requirements.

If a task is blocked by an architectural problem:

- Document the blocker.
- Identify affected requirements.
- Propose a resolution.
- Update the task status.
- Do not bypass security or quality requirements.

---

## 39. Mandatory technical research

Before finalizing the architecture, verify relevant official documentation and current library information.

Investigate at least:

- .NET 11 SDK and language compatibility.
- Runtime Async configuration and limitations.
- Appropriate union type usage and language support.
- SQL Server 2022 and 2025 capabilities.
- SMO and DacFx schema extraction options.
- SQL Server metadata permissions.
- SqlClient behavior.
- SqlBulkCopy transaction and constraint behavior.
- Database creation and transaction restrictions.
- Identity and sequence handling.
- SQL Server constraint trust.
- Circular foreign key handling.
- Temporal tables.
- SQL parser capabilities.
- Restricted expression evaluation alternatives.
- Synthetic generation libraries.
- Testcontainers compatibility.
- NuGet tool packaging.
- Cross-platform execution.
- Dependency licensing.
- Security vulnerabilities in proposed dependencies.

Prefer primary sources and official documentation.

Record relevant references in the planning documents.

Do not fabricate compatibility claims, benchmarks, package versions or test results.

If documentation is unavailable or compatibility cannot be established, identify the uncertainty and create an appropriate verification or technical spike task.

---

## 40. Mandatory architectural risk assessment

Explicitly investigate and document the following potentially difficult areas:

1. Application-ready schema extraction versus security exclusions.
2. Privacy-first profiling versus statistical usefulness.
3. Full-scale generation versus rollback resource consumption.
4. Bounded memory versus large foreign key and uniqueness tracking.
5. Create-only destination behavior versus cleanup after failure.
6. Circular relationships versus SQL Server constraint semantics.
7. Deterministic generation versus database-generated values.
8. SQL script portability versus enforceable destination safety.
9. Static schema analysis versus dynamic SQL and indirect dependencies.
10. Generic provider abstractions versus native database capabilities.
11. Restricted expression evaluation versus business rule flexibility.
12. Strict validation versus unsupported or partially supported database features.
13. Application-ready deployment versus triggers and computed values.
14. Cross-platform support versus third-party library limitations.
15. Runtime Async adoption versus SDK and dependency compatibility.
16. Basic connection string input versus credential exposure.
17. Open-source distribution versus dependency licensing obligations.
18. Default-enabled profiling versus source database permissions and production workload.

For every significant risk, document:

- Description.
- Impact.
- Likelihood or uncertainty.
- Proposed mitigation.
- Residual risk.
- Related requirements.
- Whether project owner approval is required.

Create technical investigation tasks where necessary.

---

## 41. Requirements traceability

Ensure that every mandatory version 1 requirement is covered by one or more implementation tasks.

Produce a requirements-to-task traceability mechanism.

It may be included in REQUIREMENTS.md, PLAN.md or a separate document if justified.

Verify that:

- No mandatory requirement is omitted.
- No future-only requirement is accidentally included in version 1.
- Every task supports a defined requirement or necessary engineering foundation.
- Security requirements have corresponding implementation tasks and tests.
- Every dependency refers to an existing task.
- Task dependencies do not introduce unresolved cycles.
- Acceptance criteria are measurable.
- Planning documents do not contradict each other.

---

## 42. Execution instructions for this planning session

First inspect the repository, if one already exists.

Preserve existing relevant files and conventions.

Do not overwrite existing documentation without reviewing it.

Then:

1. Consolidate the requirements from this prompt.
2. Research technical capabilities and limitations.
3. Identify contradictions and unresolved decisions.
4. Evaluate architectural alternatives.
5. Propose a suitable solution architecture.
6. Evaluate dependencies.
7. Define the security architecture and threat model.
8. Define the version 1 support matrix.
9. Define artifact and CLI contracts at the appropriate planning level.
10. Define the automated testing strategy.
11. Define quality gates.
12. Define milestones.
13. Decompose implementation into small tasks.
14. Create the required planning documents.
15. Create the master implementation plan.
16. Create every detailed task file.
17. Initialize the progress tracking file.
18. Verify documentation consistency.
19. Verify requirements traceability.
20. Present the planning results for review.

Do not implement application source code.

Do not install project dependencies merely to start implementation.

Do not create production database connections.

Do not access client data.

Do not publish repositories or packages.

Do not automatically begin executing the generated implementation tasks.

---

## 43. Final planning report

After creating the documentation, provide a concise report containing:

- Proposed architecture summary.
- Selected or recommended technologies.
- Number of milestones.
- Number of implementation tasks.
- Recommended first implementation task.
- Critical architectural decisions.
- Major technical risks.
- Security risks and residual limitations.
- Requirements conflicts.
- Unresolved decisions.
- Assumptions.
- Compatibility uncertainties.
- Dependency licensing concerns.
- Created or modified files.
- Requirements traceability verification results.

Clearly identify decisions requiring project owner approval.

The final result must be a coherent, implementation-ready planning package.

The project owner will review and approve the package before implementation begins.

**Stop after completing and reporting the implementation plan.**
