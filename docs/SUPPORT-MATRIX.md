# Version 1 support targets

Status: Proposed. **No row below denotes tested support today.** Required unsupported objects fail preflight; exclusion is only allowed for documented security exclusions with dependency failure checks. Tasks 003/032 validate uncertain features; an unsupported required feature prevents application-ready claims for that database.

| SQL feature | Schema reproduction | Generation / conditions | Task |
|---|---|---|---|
| Schemas, ordinary disk tables, columns | Required | Complete inventory; schema-only runs permitted | 006, 010 |
| PK/UNIQUE, composite and alternate keys | Required | Collation-aware domain capacity, ordered tuples | 014, 017 |
| FK 1:1/1:N/N:M, nullable/unique FKs | Required | Selection/cardinality feasibility; never copy source keys | 015, 017 |
| Self-reference, multiple/circular SCCs | Required | Deferred FK creation in new DB; trust required | 016 |
| Identity | Required | Synthetic preallocation and reseed; no source last-value | 029 |
| Sequences | Required | Definition start/increment preserved; synthetic restart; shared sequence allocation | 029 |
| CHECK | Required to preserve | Generate from supported range/list/boolean forms; unmodeled constraints block unless a supported explicit-value validation plan proves feasibility | 025 |
| Defaults/computed columns | Required to preserve | Pure supported expressions; volatile defaults disclosed; computed keys require tested strategy | 025 |
| Clustered/nonclustered, included, descending indexes | Required | Reproduce definitions/settings permitted on target | 027 |
| Filtered unique indexes | Required | Predicate subset and SQL NULL/collation semantics; arbitrary predicate blocks generation | 027 |
| Views, procedures, T-SQL scalar/table functions | Required | Parsed, inspectable, local dependencies; CREATE order and schema binding validated | 028 |
| Triggers | Required for supported safe definitions | Explicit load-safe policy; required side effects must be modeled; unknown/external effects block | 031 |
| Alias types, table types, local synonyms | Required | Resolve base type; same-database synonym target; no external synonym | 028 |
| Relevant collation/settings | Required | Whitelist compatibility, ANSI/QUOTED_IDENTIFIER semantics; physical file paths excluded | 027 |
| Temporal current/history/period objects | Investigation gate | Task 032 proves safe bounded support or makes blocked-required-feature behavior explicit; no historical source rows | 032 |
| Spatial/hierarchyid, SQL CLR UDTs | Block initially | Required native dependencies/serialization not yet demonstrated | 032 |
| Encrypted columns/Always Encrypted/TDE keys | Block confidential infrastructure | No key/certificate/credential transfer; do not fabricate functional equivalent | 007, 032 |
| Rowversion | Preserve schema | Server-generated token; excluded from logical reproducibility | 012, 033 |
| Partitioning/compression/filegroups/columnstore | Investigation gate | No production paths; target edition/capabilities must match; no silent flattening | 003, 027, 032 |
| RLS, security predicates, EXECUTE AS, signatures | Block initially | Application permission behavior cannot be reproduced by copying users/roles | 007, 028, 032 |
| Linked server, cross-database/remote synonym, credentials, users/grants, external data/execution, Service Broker infrastructure | Exclude/block | Never deploy production access infrastructure; dependent application object fails | 007, 028 |
| Encrypted/uninspectable modules, unresolved dynamic SQL | Block | Parser coverage is not proof of safety | 007, 028 |
| Memory-optimized, FILESTREAM/FileTable, graph, ledger, replication, CDC, full-text, change tracking, SQL 2025 JSON/vector and new engine features | Detect/block pending investigation | Explicit capability scan, no default acceptance | 003, 032 |

## Generator matrix

| Types or semantics | Target strategy / boundaries | Task |
|---|---|---|
| tinyint/smallint/int/bigint, bit | Finite exact ranges and capacity | 012, 014 |
| decimal/numeric(1..38,s), money/smallmoney | Scaled BigInteger, checked scale/range; exact SQL literals | 012 |
| real/float | Finite representable values; reject NaN/Infinity; no approximate uniqueness assumptions | 012 |
| char/varchar/nchar/nvarchar, max | Collation/encoding byte limits, trailing space behavior, LOB budget | 012, 027 |
| date/datetime/datetime2/smalldatetime/time/datetimeoffset | SQL range/precision and fixed reference date | 012 |
| uniqueidentifier | Deterministic PRNG/domain mapping; not wall-clock UUIDv7 | 011, 014 |
| binary/varbinary | Finite length and memory budget | 012 |
| XML, sql_variant, deprecated text/ntext/image | Detect/block until task 032 establishes a supported rule; no silent conversion | 032 |
| Name/address/company/currency | Pinned optional Bogus locale data plus type constraints; heuristic confidence | 021 |
| Email/phone/URL/identifiers | Reserved example domains, visibly synthetic phones/identifiers; no guarantee arbitrary plausible contact data is unassigned | 021 |
| NULL, explicit values, calculated columns | Explicit probabilities/records and typed expressions; mandatory constraints win | 013, 023 |
| FK/unique tuples | Referential tuple selection and injective domains/spill validation | 014–017, 026 |

## Script runner support

The owner approved sqlcmd-only execution for generated deployment scripts. SSMS/arbitrary clients are outside v1. No sqlcmd variant/version/platform is tested today. Task 030 must record exact variants/versions and the secure invocation from [CONTRACTS](CONTRACTS.md), including substitution/unsafe-command controls, SQL-error exits and validated TLS. Missing runner infrastructure blocks the affected script test; never install a runner automatically.

## Platform matrix

Clients target Windows x64, Linux x64, macOS x64/Arm64 on vendor-supported .NET 11 OS versions. Other CPU/OS combinations remain unclaimed until tested. SQL Server 2022/2025 are remote or isolated test instances, not macOS-native servers. Testcontainers is the preferred disposable harness on supported Docker hosts; macOS/Arm64 clients may need remote authorized x64 SQL fixtures. Do not silently enable emulation or substitute Azure SQL Edge. Authentication is SqlClient-supported SQL authentication plus platform-supported integrated authentication; Kerberos and certificate provisioning remain operational prerequisites. Task 038 verifies the built CLI and libraries in these platform cells without waiting for packaging. After task 040, task 041 separately verifies package installation, library consumption and CLI package execution across the same supported OS/CPU and applicable authentication/TLS/SQL cells. Both evidence sets are mandatory for release; a built-binary result alone does not establish package support. SQL 2022 compatibility level 160 and SQL 2025 levels 160/170 need explicit tests. Do not infer engine support from compatibility level alone.
