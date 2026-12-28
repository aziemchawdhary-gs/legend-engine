# Release risk analysis: `legend-release-5.3` (legend-engine 5.8.0)

**Date:** 2026-12-28
**Range:** `legend-release-5.2` (`5.5.4-SNAPSHOT`) to `legend-release-5.3` (`38e55ffcb09`, tag `legend-engine-5.8.0`): 57 commits.
**Method:** review of diffs and source by three Claude Opus agents, one per area. Nothing was built or run. "Inferred" marks reasoning that was not confirmed by code or tests.

## Summary

The upgrade is not drop-in. Check the items below before rolling out 5.3. Every 5.2 backport matches its 5.3 commit, and nothing on 5.2 is missing from 5.3.

| # | Risk | Change | Affects | Action before upgrading |
|---|---|---|---|---|
| 1 | High | SQL optimizer is now opt-in (#5650) | All relational users; changed SQL, some Postgres-family queries fail again | Enable `SQL_OPTIMIZATION_ALL` to keep 5.2 behaviour; search for existing `SQL_OPTIMIZATION_` settings, as enabling a single rule now runs only that rule |
| 2 | High | legend-pure 5.116.0 (#5613) | Mixed plan-generation/executor versions, custom Pure extensions | Upgrade executors before plan generators; rebuild extension jars |
| 3 | High for Hazelcast sessions | legend-shared 1.0.9 (#5640) | Operators with Hazelcast sessions or constrained Kerberos | Name the map `session-store`; flush sessions or avoid mixed versions |
| 4 | High for protobuf users | Protobuf generation includes inherited fields (#5642) | Generated `.proto` output; possible duplicate fields or generation failures (inferred/untested) | Diff and `protoc` all generated schemas |
| 5 | Medium | Silent result changes: `limit` then `cast`/`eval` then `filter` (#5547); `extend` after `groupBy` can lose sort order (#5558) | TDS and Relation queries | Review queries of these shapes |
| 6 | Medium | Relation function mapping SQL (#5628) | `~func` mappings, unions, renamed columns | Regression-test on the real database |
| 7 | Medium | New fields such as `defaultKey` (#5621) | 5.2 components are expected to reject them (inferred) | Do not use until every component is on 5.3 |

**Upgrade path:** go to 5.8.0 directly. 5.6.0 to 5.6.2 contain the subType narrowing change (#5537) that was later reverted.

**Open item:** `Build CI` on the release commit failed 2 of 6 runs on `PostgresServerAsyncTest.testPreparedStatementBadConnectionManagement`. The cause was not established.

## Relational store, SQL generation and dialects

Range: `origin/legend-release-5.2..origin/legend-release-5.3`. This is a read-only code review: nothing was built or run. "Confirmed" means read in the diff, the 5.3 source or a checked-in test expectation. "Inferred" means reasoned from code and not executed.

**The main point.** #5650 turns off the relational SQL optimizer that 5.2 runs by default. Expect the generated SQL to change for most non-trivial relational queries. The 5.3 default is the post-processing that 5.0 and 5.1 used, so users coming from before 5.2 see much less change from it.

| Commit | PR | Title | Risk | On 5.2 already? |
|---|---|---|---|---|
| `4efcdca6ddc` | #5650 | SQL optimizer opt-in; legacy post-processing by default | **High** | No |
| `40e9a993814` | #5558 | Isolate grouped select before `extend` | **Medium** | No |
| `0d57df35ef1` | #5547 | `service(...)` in `#SQL`; also changes how `limit`/`slice` is isolated through `cast` and `eval` | **Medium** | No |
| `3f02e6e6bc7` | #5628 | Relational-to-Relation mapping conversion; also changes SQL for all relation function mappings | **Medium** | No |
| `ba1820fb688` | #5600 | Snowflake: `equal_null` only for projected values; negation pushed down in all dialects | Medium (Low if on latest 5.2) | Yes, identical (`a6b42360200`) |
| `d80880ea17e` | #5561 | Databricks: Pure Integer maps to BIGINT, not DECIMAL(19,0) | Medium (Low if on latest 5.2) | Yes, identical (`a12eddccbf2`) |
| `11c286b5995` | #5633 | Revert "Narrow subType casts after a to-many navigation" (#5537) | Medium (Low if on latest 5.2) | Yes, identical (`cfcf247f4b1`) |
| `bcf9725786c` | #5571 | New `unpivot` relation function with SQL pushdown | Low for existing queries; new feature is unproven on some databases (see below) | No |
| `f48a91d7a5d` | #5611 | Fix `STRING_AGG ... ORDER BY` crash in milestoning and sibling walkers | Low: adds a missing match case, previously a crash | No |
| `092b1a705f9` | #5597 | Test-data DDL uses the iterated tables; same-named tables from includes are created once | Low: same final tables, fewer duplicate DROP/CREATE statements | No |
| `096d5937a3f` | #5638 | Split `concat` over the function-argument limit | Low: Postgres and Aurora only, above 100 arguments; other dialects have no limit set | No |
| `c912f52a202` | #5564 | Predicate-valued CASE branches for Sybase IQ, Oracle, SQL Server | Low: earlier SQL was invalid | Yes, identical (`95e669fdf28`) |
| `0b735e3958a` | #5601 | Presto: nullable column compared to a constant | Low: SQL text changes, semantics preserved | Yes, identical (`85f27a6c027`) |
| `83707c2e3c1` | #5632 | Snowflake: HAVING and QUALIFY in the select state | Low: follow-up fix to #5600 | Yes, identical (`32e03abb2ea`) |
| `a07cd2fc247` | #5596 | Optimizer: type view-column join keys without inference | Low: only matters when the optimizer is enabled | Yes, identical (`bf716691cbf`) |
| `a3654bee88e` | #5585 | `joinStrings` over a joined semi-structured array dropped its join | Low: earlier SQL lost the join | Yes, identical (`1e7c59467ca`) |
| `622dd4bfdb2` | #5623 | Router: route a property from its source, not its last parameter | Low | Yes, identical (`c2fa64882a3`) |
| `e3b85d330c5` | #5617 | Router: look up routed sets by id | Low: performance only | Yes, identical (`e4f090b9ffa`) |
| `9627352087e` | #5550 | SQL e2e Grammar path; router accepts an instance value as the source of `from()` | Low: adds a match case | No |
| `629c4761059` | #5621 | Multi-execution `defaultKey`; touches the relational middle-tier authorizer | Low here: a composite plan with no default key now gets an explicit error (see agents 2 and 3) | No |
| `498c3fbe35d` | #5613 | legend-pure 5.116.0; many PCT manifests | Low for SQL: mostly error-message and expected-failure updates | No |
| `4fb3ff78bb8` | #5630 | Prune PCT cases; Snowflake PCT uses CTAS | Low at runtime: test-only, but about 8,400 lines of tests and manifests removed | No |
| `67ca84e3aa3`, `a7bf4a9ec75` | #5637, #5618 | BigQuery PCT expected failures | Low: manifests (#5637 also edits `pom.xml` for CI) | No |
| `d61d8535c11` | #5612 | Remove Snowflake exclusion for negated IN | None: the commit changes no files | No |

**Backport check.** Every backport in my scope has the same `git patch-id` as its 5.3 counterpart. Across both branches, the only 5.2 commits with no equivalent on 5.3 are three version bumps, so **nothing on 5.2 is missing from 5.3**. Judging by the version-bump commits, #5561 and #5585 are in 5.5.1; #5564, #5596, #5600 and #5601 in 5.5.2; #5617, #5623, #5632 and the #5537 revert in 5.5.3. Release tags confirm the placement of #5600, #5632, #5561 and the #5537 revert. Users on 5.5.0 to 5.5.2 are therefore exposed to more than the "No" rows.

### High: #5650, SQL optimizer off by default

**What changed (confirmed).** On 5.2, six rules run by default for every database: join filter push-down, subquery filter push-down, redundant subselect elimination, unused column trimming, duplicate left-join merge and unread left-join elimination. On 5.3 they run only if the query or connection enables them. Otherwise the pre-5.2 code runs: the old filter push-down, plan-time CTE extraction, and the H2 SQL planner.

**What can break or change**

1. **SQL text and plans change.** Unread columns, nested subselects and unread or duplicate left joins that 5.2 removed come back. Checked-in SQL assertions, plan snapshots and warehouse query-text matching will differ. Heavier SQL may cost more in the warehouse (inferred, not measured).
2. **Some queries that work on 5.2 fail on 5.3 (confirmed by test expectations).**
   - Postgres: 13 semi-structured tests over relation function mappings are expected failures again, for example `column person_table_0.MANAGERID does not exist`. The same 13 were removed when the optimizer arrived in #5548.
   - Likely cause (inferred): the inner select emits an unquoted alias (`as ID`) and the outer select reads a quoted one (`"ID"`). Postgres folds the first to lower case. If so, relation function mappings that are not semi-structured, and Aurora and Redshift, are also at risk.
   - SQL Server, ClickHouse and Trino: `testGroupBySize` is an expected failure again. An aggregate the dialect cannot render is no longer trimmed away when unread.
3. **Existing optimizer settings change meaning (confirmed by `testSqlOptimizerActivation.pure`).**

   | Setting carried over from 5.2 | Effect on 5.2 | Effect on 5.3 |
   |---|---|---|
   | Connection or query *disables* one rule | Other rules still run | Optimizer fully off |
   | Connection or query *enables* one rule | Normally redundant | **Only** that rule runs; legacy filter push-down is also skipped |
   | `-Dpure.options.EnableSqlOptimization_*` | Turns rules on | Never turns a rule on |

   The second row is the trap: enabling only `SQL_OPTIMIZATION_UNUSED_COLUMN_TRIMMING` silently loses all filter push-down.
4. **Safety guards in the 5.2 push-down are gone from the default path (confirmed in code and `sql-optimizer.md`).** The legacy version copies comparisons across type-coercing joins, copies LIKE-style predicates across CHAR/VARCHAR joins, and moves expressions that can fail into subselects. Wrong results or runtime cast errors are possible in those shapes (inferred).
5. **ASOF joins and lateral joins (code confirmed, failure inferred).** The legacy push-down has no ASOF exemption, so on Snowflake a pushed filter can land in the `ON` clause. Legacy CTE extraction has no lateral exemption, so a connection using the CTE post-processor can hoist a correlated subselect and produce invalid SQL.
6. **An unadvertised change to milestoned relation function mappings (confirmed).** The commit also edits `processRelationFunctionClassMapping`, so an all-versions date column is no longer passed into the function's own select. This applies whether or not the optimizer runs, and the kill switch does not undo it.

**Who is affected.** All relational users coming from 5.2, most of all those with Postgres-family databases and relation function mappings, SQL snapshots, or explicit optimizer settings.

**Test coverage.** Good for legacy H2 SQL (`Test_Pure_Relational`) and for the activation rules. The full relational suite also runs with the optimizer forced on, with SQL assertions skipped.

**Mitigation and rollback.** To keep 5.2 behaviour, set `SQL_OPTIMIZATION_ALL` as enabled in the connection's `GenerationFeaturesConfig`, or use `->withFeatureFlags([EnableSqlOptimization.ALL])` on a query. `-Dpure.options.ForceSqlOptimization` does it for a whole process, but is documented as a testing switch. Before upgrading, search connections and queries for `SQL_OPTIMIZATION_` and `SqlOptimization`. To rehearse the new default while still on 5.2, set `-Dpure.options.LegacySqlPostProcessing=true`.

### Medium: #5558, `extend` after `groupBy` now uses a subselect

**What changed (confirmed).** An `extend` over a grouped query now wraps the grouped select. Before, the new column was added to the grouped select and read the pre-aggregation expressions.

**Behaviour change**
- Results or errors change where the old SQL was wrong or rejected, such as an extended column reading a derived group key. This is the intended fix.
- **Row order can be lost.** For `groupBy -> sort -> extend`, the `ORDER BY` now sits inside the subselect and the outer select has none. The code path is confirmed (`isolateTdsSelect` does not carry `orderBy`, and `processTDSSort` does not isolate); the SQL was not generated. Databases may then return rows in any order.

**Who is affected.** TDS and Relation queries with `extend` after `groupBy`, on all dialects.

**Test coverage.** Three new PCT tests, each of which either sorts after the `extend` or returns one row. None covers sort before `extend`.

**Mitigation.** Put `sort` last. There is no switch; rollback means reverting the commit.

### Medium: #5547, `limit` followed by `cast` or `eval`, then another step

**What changed (confirmed).** The check that isolates a limited or sliced select now looks through `cast` and `eval`. For `limit(1)->cast(...)->filter(...)`, the filter now applies to the limited rows. On 5.2 the parent seen was the `cast`, so no subselect was created and filter and limit shared one select (inferred from the old code).

**Impact.** Queries of this shape can return **fewer or different rows** after upgrade. The new result is the correct one, but the change is silent and the PR title does not mention it.

**Test coverage.** Two new H2 tests: `testLimitCastFilterInSequence` and `testLimitInsideEvalThenFilterInSequence`.

**Mitigation.** Review queries that filter, group or join after a `limit`/`take`/`slice` plus `cast`. There is no switch.

### Medium: #5628, relation function mapping SQL

**What changed (confirmed).** Most of the 19,658 added lines are a new converter and an HTTP endpoint, which are additive. Two edits affect existing users:
- `pureToSQLQuery.pure`: when a relation function's select moves into a subselect, a column renamed by the function keeps its new name. It used to be renamed back to the source column.
- `cluster.pure`: operation (union) set implementations now route their relation function members before the store is resolved.

**Impact.** Generated SQL changes for relation function mappings, at least in alias numbering (two existing expectations changed). Renamed columns that were unreachable before should now resolve. A regression would show as an unknown-column error at the database.

**Who is affected.** Users of relation function (`~func`) mappings, especially with renamed columns or unions.

**Test coverage.** Strong on H2 (`groupedExtendedSource`, `r2r*` tests, about 30 golden files). I found no equivalent run on other databases.

**Mitigation.** Regression-test relation function mappings on the real database. There is no switch.

### Medium, already on 5.2: #5600, Snowflake null-safe equality

**What changed (confirmed).** Snowflake now uses `equal_null` only for projected values. Filters, joins and CASE conditions use `(a = b or (a is null and b is null))`. The commit cites union joins going from minutes to tens of minutes with `equal_null`. In shared code, `not` over a compound containing a null-safe comparison is now pushed inward, which changes SQL text in **every dialect**.

**Impact.** Snowflake query plans change, normally for the better. HAVING and QUALIFY needed a follow-up (#5632), so **avoid a 5.2 build that has #5600 without #5632** (5.5.2 by my reading).

**Test coverage.** Snowflake SQL-string tests cover projection, filter, CASE, negation and union joins. **Mitigation:** none needed on the latest 5.2; no switch.

### Medium, already on 5.2: #5561, Databricks integer types

**What changed (confirmed).** Despite its title, the PR maps Pure `Integer` to **BIGINT**, not INT. `Int`, `SmallInt` and `TinyInt` map to native types instead of DECIMAL, and unsigned types widen to the next signed type.

**Impact.** Casts and generated column types change from `DECIMAL(19,0)` to `BIGINT`. Consumers that check result types, or tables created from generated DDL, may see a different type. Arithmetic typing can differ too (inferred).

**Test coverage.** The commit adds no tests; Databricks PCT runs only in the cloud profile. **Mitigation:** check typed consumers and DDL. No switch.

### Medium, already on 5.2: #5633, revert of subtype-cast narrowing

**What changed (confirmed).** The router no longer narrows a `subType` cast that follows a to-many navigation. This restores the behaviour from before #5537, and the tests added with #5537 are deleted.

**Impact.** Users on an early 5.2 build that contains #5537 may see `subType` queries over unions or inheritance generate different SQL, and the original ENGINE-6222 problem returns. The latest 5.2 already has the revert. **Mitigation:** test `->subType(@X)` after to-many navigations if upgrading from 5.5.2 or earlier.

### Watch item: #5571, `unpivot` on databases not verified live

Existing queries are unaffected. For new use, code comments say the native Snowflake, Databricks and Oracle syntax was not verified on a live instance by the author. Known gaps recorded in the manifests: Snowflake rejects measures of mixed types, and the unpivot-then-pivot round trip fails on BigQuery and H2, among others.

### Coverage caveat

#5630 removed many window-frame (`reduce`), `union`/`unionAll` and trigonometry PCT cases as redundant. I found no runtime change in it apart from a Snowflake CTAS helper used by the PCT adapter. Fewer dialect cases now guard window-function SQL.

## Language, APIs, dependencies and build

Range: `origin/legend-release-5.2` (5.5.4-SNAPSHOT) to `origin/legend-release-5.3` (tag `legend-engine-5.8.0`, `38e55ffcb09`). Everything below was read from diffs; nothing was built or run. "Inferred" marks conclusions not directly shown by code or CI.

**Overall**

- The only third-party or Legend version changes in the root `pom.xml` are legend-pure 5.114.0 to 5.116.0 and legend-shared 1.0.5 to 1.0.9. A `go-offline-maven-plugin` entry (1.2.8) is also added for CI.
- No `pom.xml` was added, deleted or renamed, so no module or artifact appears or disappears. The JDK, Dropwizard and ANTLR versions do not change.
- Protocol changes are all additive optional fields. Old models and plans still read on 5.3. The reverse is not safe: the shared object mappers do not disable `FAIL_ON_UNKNOWN_PROPERTIES`, so 5.2 rejects JSON that uses a new field. Nulls are not written, so 5.2 is affected only when a new feature is used.
- Only one commit in this section (#5614) is already on 5.2.

| Commit | PR | Title | Risk | On 5.2? |
|---|---|---|---|---|
| `7ad061a447a` | #5640 | legend-shared 1.0.5 to 1.0.9 | **High** if Hazelcast sessions are used, otherwise Low | No |
| `498c3fbe35d` | #5613 | legend-pure 5.114.0 to 5.116.0 | **High** | No |
| `790bfd129c1` | #5642 | Protobuf: inherited fields, valid proto3 | Medium | No |
| `a6c71e64909` | #5607 | Grammar: lex in runs, SLL before LL | Medium | No |
| `0d57df35ef1` | #5547 | `service(...)` in `#SQL{}#`, island dependency ordering | Medium | No |
| `8c68a611b56` | #5556 | Legend SQL core `substr` | Medium | No |
| `3f02e6e6bc7` | #5628 | Relational to Relation mapping conversion | Medium | No |
| `629c4761059` | #5621 | Optional `defaultKey` on multi execution | Medium | No |
| `bcf9725786c` | #5571 | `unpivot` relation function | Low (compiler side) | No |
| `4a0b6b18873` | #5626 | GraphQL store: drop list element when variable is missing | Low | No |
| `446a98c8742` | #5614 | GraphQL API accepts `variables` as a JSON object | Low | **Yes** (`ffc954b3308`) |
| `c3c802ae543` | #5629 | OpenAPI: precise primitives for Data Product services | Low | No |
| `56e5ad8fa57` | #5644 | Data space `InScopeForBarRaising` stereotype | Low | No |
| `9627352087e` | #5550 | SQL e2e Grammar path; Postgres server `--runtime`/`--mapping` | Low | No |
| `38e55ffcb09` | #5649 | Class path filter uses binary name, not URI | Low | No |
| `68b86c78128` | #5647 | INFO logging for http-server tests | Low | No |
| `689963e9304` | #5557 | SQL e2e expectations | Low (tests) | No |
| `4fb3ff78bb8` | #5630 | Prune redundant PCT cases | Low (less coverage) | No |
| `a7bf4a9ec75`, `67ca84e3aa3` | #5618, #5637 | BigQuery PCT expected failures | Low (tests) | No |
| `ab022a5d81c` | #5631 | EMIT snapshot taken before tests | Low (test tool) | No |
| `c8ed333aad6` | #5576 | EMIT docs and skills | Low (docs) | No |
| `8b0b7783b3b`, `8066b6ed660` | #5555, #5570 | Release-branch workflow changes | Low (CI) | No |
| `30ca66b0157`, `fa17df343e6`, `fba9311ca5e`, `972e2f0d7ed`, `e07ed2eb16f` | n/a | Version bumps | Low | n/a |

### High: legend-shared 1.0.5 to 1.0.9 (#5640)

**What changed** (the engine PR is one line with no description; this comes from the legend-shared diff)

- **Hazelcast map name is now fixed.** 1.0.5 accepted a Hazelcast config with exactly one map, of any name. 1.0.9 requires a map named `session-store`, and throws `IllegalStateException` while building the session store if it is missing.
- **Kerberos session format changed.** `KerberosProfile` now always writes the ticket slot, null if there is no ticket. In 1.0.5, a profile without a ticket wrote nothing.
- **Kerberos profile no longer saved in the session** for `ConstraintKerberosClient` (`setSaveProfileInSession(false)`).
- **Request log** now records the authenticated user again when Dropwizard's default logback-access log is used.
- **Static assets** that are not text no longer carry a charset.

**What could go wrong**

- A deployment whose Hazelcast map has another name fails at startup or on security configuration.
- During a rolling upgrade with a shared Hazelcast cluster, ticketless sessions written by the old format can fail to deserialise in the new nodes (inferred from the two formats).
- Clients using `ConstraintKerberosClient` may need to present a SPNEGO token on every request instead of relying on the session copy (inferred).
- The new `clientOnly: true` option cannot be used with the stock `Server`. It creates the bundle with the one-argument constructor, so the instance supplier is null and would throw a `NullPointerException`.
- User names newly appear in access logs, which may matter for log retention rules.

**Who is affected:** operators using Hazelcast sessions or constrained Kerberos. Others see only the log and asset changes.

**Tests:** legend-shared added tests for session round trips, request logging and asset content types. legend-engine has no Hazelcast test or config.

**Mitigation:** rename the map to `session-store` before upgrading; flush sessions or avoid mixed versions. **Rollback:** the version property can be reverted on its own, as the PR changed nothing else.

### High: legend-pure 5.114.0 to 5.116.0 (#5613)

**What changed**

- **`monthNumber`** on a year-only date now throws `Cannot get month for 2017`. Generated Java used to return -1.
- **Generated plans call a new method**, `Library.monthNumber`, in `legend-engine-executionPlan-dependencies`.
- **`toMultiplicity(@[o])`** in compiled mode now checks a multiplicity parameter; it used to pass any size through.
- **`toRepresentation`** (and `%r`) now escapes characters outside printable ASCII as `\uXXXX`. Enum values, units, `Byte` and `%latest` also print differently.
- **Error text changed**: `Cannot divide 1 by zero` instead of `Cannot divide by zero`; variant `to()` failures now read `Cannot convert JSON string "1.25" to Integer`.
- **Variant to Integer**: `"--5"` is now accepted and non-ASCII digits are rejected.
- **`CoreGen.format` and `CoreGen.toRepresentation` were removed.**

**What could go wrong**

- **Mixed versions:** a Java plan using `monthNumber`, generated on 5.3 and run by an executor with 5.2 libraries, has no such method to call. This is the only new `Library` method in the range.
- **Prebuilt extension jars:** Pure code compiled to Java against 5.114 that uses `format` must be regenerated, or it fails to link.
- **Custom compiled Pure code** can now fail at `toMultiplicity(@[o])` where it previously carried on. In the engine repo, only PCT and reverse-PCT adapters use the parameter form.
- **Printed Pure text** changes for non-ASCII strings. The Legend grammar accepts and unescapes `\uXXXX`, so it still reads back correctly, but stored text and golden files will differ.
- Code or alerts that match the old error messages stop matching.

**Who is affected:** services with separate plan generation and execution versions; owners of custom Pure extensions; anyone matching on error text.

**Tests:** good for new messages (Java tests and PCT). H2, DuckDB and the Java binding were run by the author; the commit says other databases' expected errors were updated without running them. I found no mixed-version test.

**Mitigation:** upgrade executors before plan generators; rebuild all extensions with the 5.116.0 plugin. **Rollback:** not a clean version revert, because engine code and PCT manifests changed in the same commit.

### Medium: protobuf generation (#5642)

**What changed:** messages now include inherited fields, numbered `1000 × distance in the hierarchy + position`. Enums from other packages are now imported, enums are indented, and empty `oneof` blocks are dropped. A new optional `enumScoping` setting defaults to the old layout.

**What could go wrong**

- Generated `.proto` files change for classes with superclasses. A class's own fields keep their numbers, so the wire change is additive. The `oneof` renumbering only touches classes whose earlier output reused field number 1 and was already invalid.
- Adding a class in the middle of a hierarchy later renumbers inherited fields, which would break wire compatibility.
- Generation now fails for more than 999 properties in a class or more than 19 classes in a hierarchy.
- If a subclass redeclares a parent's property, both are emitted under one name (inferred; I saw no de-duplication).

**Who is affected:** users generating Protobuf schemas, especially with checked-in output.

**Tests:** about 260 added lines of Pure tests. **Mitigation:** regenerate and diff schemas before publishing. **Rollback:** self-contained revert.

### Medium: grammar parsing, SLL before LL (#5607)

**What changed:** the code, Pure, Mapping, Relational, Service and Data Quality parsers first try ANTLR's faster SLL mode, then re-parse with full LL on a syntax error. The section lexer now reads text in runs rather than one character at a time.

**What could go wrong**

- ANTLR documents that an SLL parse either matches the LL result or reports an error, so valid models should parse the same. The residual risk is an unnoticed difference in a path that every model goes through.
- Invalid input is parsed twice, so error responses for large models are slower.
- After a successful parse, the parser keeps the bail-out error handler and has no listeners. Engine code only reads the finished tree, but an external extension that reuses that parser would lose normal error messages.

**Tests:** the commit added **no tests** and has no description or measurements. It relies on the existing grammar suites.

**Mitigation:** parse a corpus of real models on both versions and compare the JSON. **Rollback:** clean and small; remove `TwoStageParsing` calls.

### Medium: `#SQL{}#` service sources and compile ordering (#5547)

**What changed:** `#SQL` can read from `service('/pattern')`. The compiler gets a new optional extension hook so islands can declare what must compile first. `from()` calls are now kept in `#SQL` output.

**What could go wrong**

- Columns from `func('...')` now take the function's declared types, not its body's. A body column of `Varchar(200)` declared as `String` becomes `String`. This is documented in ADR-004.
- Islands in a relation mapping's `~src` now add dependencies. Reading a service that uses the same mapping is reported as a circular dependency and fails the compile.
- The same commit changes when SQL generation isolates a sub-select after `eval` or `cast`, so some queries gain a nested select. See the relational section.
- Embedded runtimes and service execution options are not supported for service sources.

**Who is affected:** users of `#SQL{}#`. Existing compiler extensions keep working because the new methods have defaults.

**Tests:** strong, covering ordering, parallel compilation, cycles and H2 parity. ADR-004 says the Docker Postgres suite was not covered. **Rollback:** hard on its own, as #5556 and #5621 later edit the same file.

### Medium: Legend SQL `substr` (#5556)

**What changed:** `core_substr` is added with Postgres one-based behaviour. Plain `substr` and `substring` deliberately keep their old behaviour. However, the shared helper was changed, so `CAST(x AS VARCHAR(n))` and `to_char` with `YYY`, `YY` or `Y` now use the correct indexing.

**What could go wrong:** results change for those casts and formats when evaluated in memory, or on relational stores with the `correctSubstringIndexing` option on, where they were off by one. With the option off, relational SQL should be equivalent (inferred from the index conversion). Users may also be confused that `substr` and `core_substr` differ.

**Tests:** transpile tests, plus three parity cases moved from failing to passing. **Mitigation:** compare SQL queries with length-limited casts over model-to-model services. **Rollback:** small revert.

### Medium: Relational to Relation mapping conversion (#5628)

**What changed:** a new endpoint, `POST pure/v1/compilation/autofix/transformRelationalToRelationMapping`. It shares a path with the existing `Autofix` resource; the sub-paths do not clash.

**What could go wrong**

- The endpoint is opt-in, but the commit also changes shared code: the router now routes relation function sets inside operation (union) mappings, and `pureToSQLQuery.pure` changes column naming in sub-selects.
- The grammar composer now prints a constant string property as `('abc')`, so saved text can differ.
- Conversion can be partial. The mapping still compiles and only the returned diagnostics show what was left out.

**Tests:** 38 golden conversions plus result comparisons. **Mitigation:** make clients show diagnostics; regression-test union mappings over relation functions. **Rollback:** remove the endpoint registration, but keep in mind the shared changes stay.

### Medium: `defaultKey` on multi execution (#5621)

**What changed:** a service multi execution can name a default key, used when the caller omits it. It adds an optional field to `PureMultiExecution` and `CompositeExecutionPlan`, plus grammar, SQL, OpenAPI, Power BI, search and data space support.

**What could go wrong**

- Services that do not use it keep their JSON unchanged.
- A model or plan that sets it fails to read on 5.2 components (engine, SDLC, executors) because of the unknown field.
- Code that rebuilds a `CompositeExecutionPlan` with the old three-argument constructor silently drops the default.
- With a middle-tier authorizer configured, authorizing a composite plan without a default key now throws a clear error. The old code looked up a plan by the key's name rather than its value.

**Tests:** broad, across grammar, compiler, execution, SQL and validation. **Mitigation:** do not author `defaultKey` until every component is on 5.3. **Rollback:** safe only while no stored model uses it.

### Notes on Low items worth knowing

- **`unpivot`:** Snowflake and Databricks native SQL was not verified live, according to the PR. An empty `~[]` now gives a proper compile error; before, it hit a null pointer.
- **GraphQL store (#5626):** the default protocol version `v1_33_0` rejects the new `dropInstanceWhenAbsent` feature with an assertion, so it needs `vX_X_X`. Conflicting argument names are now renamed instead of failing, and HTTP error text changed.
- **Postgres server (#5550):** non-2xx engine responses now raise an error directly, and a failed request is no longer sent twice.
- **Test logging (#5647):** production logging is unchanged. The http-server module publishes a test-jar, so projects using it will pick up its `logback-test.xml`, which logback prefers over `logback.xml`.
- **Release workflow:** creating a full-stack branch now needs `FINOS_GITHUB_TOKEN`.

### CI state of the release commit

`Build CI` ran six times on `38e55ffcb09` and failed twice. Both failures were `PostgresServerAsyncTest.testPreparedStatementBadConnectionManagement`, with a null `getMetaData()`. The same commit passed four times, so the test is intermittent. The test file was not changed in this range, but I did not establish the cause, and a real concurrency fault in the Postgres server is not ruled out.

## M2M, Java code generation and execution

Range `origin/legend-release-5.2..origin/legend-release-5.3` (5.3 tip `38e55ffcb09` is contained in tag `legend-engine-5.8.0`; the last 5.2 tag containing the 5.2-only fixes is `legend-engine-5.5.3`). This section is from reading diffs and surrounding code. Nothing was built or run. Statements marked *(inferred)* are reasoning from the code, not something a test shows.

**Backports.** `git cherry` reports every non-version-bump commit that exists only on 5.2 as patch-equivalent to a commit on 5.3. So all backports match, and nothing on 5.2 is missing from 5.3. Rows marked "Yes" are therefore already live for anyone on the 5.2 tip (5.5.3) and carry little upgrade risk from there. Someone upgrading from 5.5.0 to 5.5.2 gets some of them for the first time.

### Commits

| Commit | PR | Change | Risk | On 5.2 already? |
|---|---|---|---|---|
| `790bfd129c1` | #5642 | Protobuf generation: inherited fields, enum imports, no empty `oneof` | **High** | No |
| `498c3fbe35d` | #5613 | legend-pure 5.116.0 (Java binding part): `monthNumber` calls new `Library.monthNumber`; divide/rem messages; stricter variant `to()` | **Medium** | No |
| `0bc657b3d54` | #5620 | M2M: generate Java types for properties read on instances not from the source | **Medium** | No |
| `629c4761059` | #5621 | Optional `defaultKey` on multi execution; composite-plan key lookup and middle-tier authorization changes | **Medium** | No |
| `4a0b6b18873` | #5626 | GraphQL store: drop list element when a variable is missing; argument renaming; new plan field | **Medium** | No |
| `11c286b5995` | #5633 | Revert of subType narrowing after to-many navigation (#5537) | **Medium** (Low from 5.5.3) | Yes, `cfcf247f4b1` (#5622) |
| `6df9b8ca501` | #5643 | M2M: owner subtrees and unfetched properties found in one walk | Low | No |
| `38e55ffcb09` | #5649 | `MemoryFileManager` filters the class path by binary name, not URI | Low | No |
| `c3c802ae543` | #5629 | OpenAPI: map precise primitives, only for services querying a data product | Low | No |
| `ab022a5d81c` | #5631 | EMIT test harness: snapshot before tests | Low (test tooling) | No |
| `622dd4bfdb2` | #5623 | Router: route a property from its source, not its last parameter | Low | Yes, `c2fa64882a3` |
| `e3b85d330c5` | #5617 | Router: look up routed sets by id (performance) | Low | Yes, `e4f090b9ffa` |
| `446a98c8742` | #5614 | igraphql: `variables` accepted as a JSON object as well as a string | Low | Yes, `ffc954b3308` |
| `8238ef5853a` | #5599 | M2M: class-only markers in source tree back-edges | Low | Yes, `ade28177875` |
| `cb602c4702d` | #5593 | `simpleClassName()`; `.name` on an element literal now rejected in generated Java | Low | Yes, `0ae9ced7711` |
| `d0d9c03082d` | #5586 | Single-value branch wrapped in a list takes the target element type | Low | Yes, `36fdb6ddae9` |
| `a3654bee88e` | #5585 | `joinStrings` over joined semi-structured array keeps its join in an M2M chain | Low | Yes, `1e7c59467ca` |
| `5ab08aa4529` | #5583 | Compilable Java for fold with one-value start and list result | Low | Yes, `f29cb5fc783` |
| `fd87f199e57` | #5572 | Enumeration value accepted for a parameter typed `Enum` | Low | Yes, `981bccecd63` |
| `2a3a8482e63` | #5568 | `null` for an untyped empty value used as a single value | Low | Yes, `224d5616b1a` |
| `8afd2912e07` | #5566 | Copy subType graphFetch node below a passed-through object | Low | Yes, `af37f499910` |
| `eda295f843c` | #5562 | Keep `Map` type arguments in generated Java | Low | Yes, `77eace9bfe3` |
| `f8112938e53` | #5563 | Unary minus typed as the unboxed operand type | Low | Yes, `b668fcec7e9` |
| `87300aee9cf` | #5559 | Parenthesise a conditional used as a condition | Low | Yes, `c145bc1e205` |

### High: #5642 protobuf generation output changes for most models with inheritance

**What changed.** `pureToProtobuf.pure` now emits a class's inherited properties as well as its own. Own properties keep numbers 1..n. Each ancestor gets a block of 1000 by its position in a nearest-first walk: 1001.. for the first ancestor, 2001.. for the next. Types reachable only through inherited properties are now generated too, enum types from other packages are now imported, and a class with no properties and no subtypes no longer gets an empty `oneof`.

**What a user will see**

- Regenerated `.proto` files differ for any class with a superclass that has properties: extra fields, and possibly extra messages and imports. Generated client code and checked-in schemas will change.
- **Regression, duplicate field names.** `messageFields` maps over every class in the hierarchy and does not remove overridden properties. Pure allows a subclass to redeclare a property with the same type (legend-pure `TestClassPropertyOverride.testSimpleOverride`). Such a class now gets the same field name twice in one message, which protoc rejects *(rejection inferred)*. Before, only the subclass's own field was emitted. No test covers this.
- **Regression, generation can now throw.** The type map has no entry for `Decimal`, `StrictTime`, `Binary` or precise primitives, and the lookup ends in `toOne()`. A subclass whose out-of-scope superclass has such a property used to generate, because the inherited property was dropped. It now fails. No test covers this.
- **Field numbers depend on hierarchy shape.** Inserting a class into the hierarchy, or changing the order of superclasses, moves the blocks and so changes the wire numbers of inherited fields. This is a new long-term compatibility hazard.
- New hard limits: 999 properties per class and 19 classes per hierarchy, each an assertion failure.

**What is not broken.** Numbers of a class's own fields do not change. `oneof` members of a class with its own properties move from 1.. to 1001.., but the old numbers always clashed with the own fields, so that schema was never valid. The new `enumScoping` option defaults to `PACKAGE`, which keeps the existing enum form.

**Affected.** Users of protobuf generation from a model or binding.

**Tests.** Good for the intended cases (leaf class, multi-level inheritance, enum scoping, legacy flow). None for overridden properties, unmapped inherited types or multiple inheritance.

**Mitigation.** Diff generated `.proto` files before and after upgrading, and run protoc on them. There is no switch back to the old output, so rollback means reverting the commit, which is self-contained. Removing overridden properties by name in `messageFields` would fix the first regression.

### Medium: #5613 `monthNumber` in generated Java, and plan compatibility

**What changed.** Generated Java for `monthNumber` calls `Library.monthNumber(date)` (returns `long`) instead of `date.getMonth()` (returned `int`). That method is new in 5.3 and does not exist on 5.2.

**What a user will see**

- **A plan generated by 5.3 that uses `monthNumber` will not run on a 5.2 executor.** The plan carries Java source that is compiled against the executor's own dependencies jar, where the method is missing. This matters if plan generation is upgraded before the execution servers or packaged service jars, or if execution is rolled back while keeping 5.3 plans. Old plans on new executors are fine.
- `monthNumber` on a year-only date (`%2017`) used to return `-1` silently. It now fails with "Cannot get month for 2017".
- Divide and rem by zero now say "Cannot divide 5 by zero" instead of "Cannot divide by zero". Only matters to code matching the text.
- Variant `to()` in the compiled Pure runtime gives new error messages, and `to(@Integer)` now accepts strings such as `"--5"` and rejects non-ASCII digits.

**Affected.** M2M and in-memory queries using `monthNumber`; anyone running mixed engine versions.

**Tests.** `TestLibrary` covers the new method. The commit message says the expected generated code is checked only by an AlloyOnly test that no build in this repository runs. Nothing tests mixed versions.

**Mitigation.** Upgrade executors before plan generators, and regenerate plans if rolling back. The wider legend-pure upgrade is covered in the dependencies section.

### Medium: #5620 (with #5643) M2M source tree records unfetched properties

**What changed.** When a mapping helper reads properties on an instance that cannot come from the source (for example a parameter passed `[]`), `calculateSourceTree` now records those properties on the tree root in `requiredUnfetchedProperties`. `typeInfo.pure` then adds them to the generated Java types. The data is not fetched. This runs for in-memory M2M and also for the service store, which calls `calculateSourceTree`.

**Failure scenarios**

- The target case used to produce Java that did not compile, so most affected mappings were already failing. That limits the downside.
- "Unreachable" is worked out from class relationships one step from the owner. If a property is wrongly judged unreachable, the plan gains extra getters and types, giving larger generated Java *(inferred)*.
- Adding a recorded association property also adds the property at its other end, and adding a qualified property adds everything its body reads. Neither step has a size limit *(inferred)*.
- Reads on platform classes are excluded by package prefix (`meta::pure::metamodel::`, `meta::pure::functions::`). Platform classes elsewhere under `meta::` are not excluded.

**#5643** rewrites the search as a single walk. I compared old and new logic case by case and they give the same trees and properties, so I rate it Low. It appears to be a performance follow-up to #5620.

**Tests.** Good: source tree unit tests for both commits, an EMIT model, and an end-to-end test in `TestM2MGrammarCompileAndExecute`.

**Mitigation.** Regenerate plans for a sample of large M2M services and compare generated Java size and plan time. If reverting, revert #5643 first, then #5620.

### Medium: #5621 `defaultKey` on multi execution

The feature is opt-in, but some shared code changed for everyone.

**Changes that apply without using the feature**

- **Middle-tier authorization of composite plans.** `isMiddleTierPlan` and `evaluate` used to look up the plan under the key's *name* rather than its value, normally got `null`, and hit a null pointer. `ExecutePlan` now resolves the selected single plan first and authorizes that. Requests that used to error can now succeed, or return 403 when not authorized. Direct callers of `evaluate` with a composite plan and no `defaultKey` now get an `IllegalArgumentException`.
- **Key lookup.** If the key accessor returns `null`, the request parameters are now also checked before failing. An empty key list now gives the "No key was passed" error instead of an index error.
- **SQL source selection** prefers the match with the most keys instead of the first one. Only matters where one source's keys are a subset of another's.

**Changes only when `defaultKey` is set**

- **Older engines cannot read it.** The plan mapper does not turn off Jackson's fail-on-unknown-property default, so a 5.2 executor will reject a composite plan containing `defaultKey`, and a 5.2 engine will reject such a model *(inferred from mapper setup)*. When unset the field is omitted, so existing services are unaffected.
- A caller that forgets the key silently gets the default execution, which may be the wrong environment, instead of an error.
- `isMiddleTierPlan` and `evaluate` check only the default plan when given a composite plan with a `defaultKey`. The engine's own `ExecutePlan` passes the selected plan, so it is safe. A custom caller passing the composite would authorize the default while running another key.

**Tests.** Strong: dedicated tests for the plan class, authorizer, service runner, grammar, compiler, post validation, SQL provider, OpenAPI and Power BI, plus an EMIT model.

**Mitigation.** Do not set `defaultKey` until every executor and model consumer is on 5.3. Embedders with a custom authorizer should check they pass a single plan.

### Medium: #5626 GraphQL store list arguments

**What changed.** A new stereotype `dropInstanceWhenAbsent` on a filter class property drops that list element when its optional variable is missing at execution. The element is resolved at run time from a new plan field, `listVariables`.

**Failure scenarios**

- **The feature does not work on the current production protocol.** `PureClientVersions.production` is `v1_33_0`, and the `v1_33_0` transfer function asserts that `listVariables` is empty. A stereotyped model with a missing-able variable fails plan generation with "dropInstanceWhenAbsent arguments are not supported by protocol version v1_33_0". It works only with `vX_X_X`.
- Older executors do not know `listVariables`, so do not send them such plans.
- **Changed without the stereotype:** two literal arguments with the same name but different values used to fail plan generation. They now get distinct variable names such as `employee_id`. A literal list inside a filter instance now renders as a list instead of failing. HTTP error text now includes the reason phrase, prefers GraphQL error messages, and is cut at 1000 characters. Code matching old query text or errors in those cases needs updating.

**Affected.** GraphQL store users only. The store itself is recent (#5454) and is in both releases.

**Tests.** Good unit coverage of the resolver, plan generation and naming, and an end-to-end test class was extended.

**Mitigation.** Avoid the stereotype on `v1_33_0`. Existing models without it keep the same plan shape, except in the collision cases above.

### Medium: #5633 revert of subType narrowing (#5537)

**What changed.** #5537 made `->subType(@X)` after a to-many navigation prune union members that cannot be `X`. It is reverted in full: only `routing.pure` and tests changed, and the ten tests from #5537 were removed.

**Who sees a change depends on the starting version**

| Release | Narrowing (#5537) |
|---|---|
| 5.5.0, 5.5.1, 5.5.2 | Present |
| 5.5.3 | Reverted |
| 5.6.0, 5.6.1, 5.6.2 | **Present** |
| 5.7.0, 5.8.0 | Reverted |

- From 5.5.3 to 5.8.0: no change.
- From 5.5.0-5.5.2 or 5.6.x: unions are no longer pruned for this query shape, so generated SQL goes back to including every union member. Expect different SQL text and possibly slower queries.
- From 5.5.3 to any 5.6.x: the reverted behaviour comes **back**. Skip 5.6.x.

**Tests.** With the ten tests removed, nothing guards this query shape in either direction. The revert commit gives no reason, so the original defect is not documented there.

**Mitigation.** Go straight to 5.7.0 or later. Re-baseline any stored SQL for `subType` over unions.

### Upgrade checks for this area

1. Diff and compile (protoc) all generated `.proto` files.
2. Upgrade executors before plan generators; regenerate plans if rolling back.
3. Go from 5.5.3 straight to 5.8.0, not through 5.6.x.
4. Hold off on `defaultKey` and `dropInstanceWhenAbsent` until the whole estate is on 5.3, and for the latter until a production protocol version supports it.
