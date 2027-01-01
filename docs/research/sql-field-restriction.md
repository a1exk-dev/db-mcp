# How tools limit fields in SQL queries, and how clients get around the limits

Research for [How tools limit fields in SQL queries, and how clients get around the limits](https://github.com/a1exk-dev/db-mcp/issues/5). Date of the sources: 2027-01-01.

This document gives facts and a comparison. It does not select an approach.

## Summary

- **A mask on the result does not stop inference.** When the database filters, sorts, or joins on the real value, a client can find the value with guesses. Microsoft documents this limit for SQL Server. A local test recovered a 3-digit value in 27 queries.
- **A rule on result column names is the weakest approach.** An alias or an expression changes the name. Two of the MCP servers below document this gap.
- **Two approaches close the filter path.** One refuses each query that reads a sensitive column in any clause. The other replaces the column with its mask before the filter runs.
- **The engines name the source of a plain result column, but not of an expression.** PostgreSQL stops at a view. SQLite reports only the first branch of a `UNION`. This metadata does not include the columns that a filter reads.
- **The SQLite authorizer has gaps in released versions.** In tests, versions 3.54.1 and 3.55.0 did not report all columns of `JOIN ... USING` and `NATURAL JOIN`. The development branch reported them.
- **Native masks are not available on all three engines.** PostgreSQL needs an extension. MySQL needs Enterprise Edition 9.7 for mask policies. SQLite can only return `NULL`.

How to read the claims:

- A link marks a sourced fact.
- **Inference** marks a conclusion of this research.
- **Test** marks a result from a throwaway in-memory SQLite database or a parser run. The last section gives the details.

## Where each approach applies the rule

| Approach | Point of the rule | Result for a sensitive field | Can a filter, sort, or join use the real value? |
|---|---|---|---|
| Result mask by column name | Result | Mask | Yes |
| Result mask by value pattern | Result | Mask, if the pattern matches | Yes |
| SQL check that refuses references | SQL text, as a parse tree | Error | No, if the check covers all clauses |
| SQL rewrite | SQL text, as a parse tree | Placeholder | Depends on the rewrite |
| View without the column, or with a mask | View plus permissions | Missing or masked | No, if the client cannot read the table |
| Column privilege | Database permissions | Error | No for PostgreSQL |
| PostgreSQL Anonymizer | Query analysis in the engine | Mask | No (**inference**) |
| MySQL mask policy | Name resolution in the engine | Mask | No (**inference**) |
| SQL Server mask | Engine result | Mask | Yes |
| SQLite authorizer | Statement preparation | `NULL` or error | No, except for the gaps below |
| Fixed operations | No free SQL | The author of the operation decides | Only through the parameters of the operation |

## How each approach handles SQL forms

| Approach | Alias | Expression or function | `SELECT *` | View | Subquery or CTE |
|---|---|---|---|---|---|
| Result mask by column name | Bypass | Bypass | Masked | Bypass if the view renames the column | Bypass if a name changes |
| SQL check that refuses references | Refused | Refused | Needs the schema, or a refusal of `*` | Needs the view definition | Refused |
| Column privilege | Refused | Refused | Refused | The view owner's privileges apply | Refused |
| PostgreSQL Anonymizer | Masked | Computed from the mask | Masked | Table rules do not apply | Masked (**inference**) |
| MySQL mask policy | Masked | Computed from the mask | Masked (**inference**) | `INVOKER` views use the invoking user | Masked (**inference**) |
| SQL Server mask | Masked | Masked with the default function | Masked | Not examined | Not examined |
| SQLite authorizer with `SQLITE_IGNORE` (**test**) | `NULL` | Computed from `NULL` | `NULL` | `NULL` | `NULL` |

Without another source, the first two rows are **inference** from how each approach works.

## Existing database MCP servers

Most popular servers limit statements, not fields:

- The archived reference PostgreSQL server runs the SQL in a read-only transaction and returns all rows ([source](https://github.com/modelcontextprotocol/servers-archived/blob/9be4674d1ddf8c469e6461a27a337eeb65f76c2e/src/postgres/index.ts)).
- `crystaldba/postgres-mcp` in restricted mode "can still read any data that role can read" ([README](https://github.com/crystaldba/postgres-mcp/blob/d5cce9ac5a61f39988cb2d231b09dd03ebfd1d65/README.md)).
- `bytebase/dbhub` calls its function list "a guardrail by name, not a boundary". It names a least-privilege account as the security boundary ([source](https://github.com/bytebase/dbhub/blob/e78fd5af6b4261a7ef23a023eaeebdf9cee9ee90/src/utils/read-only-rules.ts)).

These servers and tools limit fields:

| Tool | Method | Documented limits |
|---|---|---|
| [`FreePeak/db-mcp-server`](https://github.com/FreePeak/db-mcp-server/blob/bc2c8e272b453656fb5b124bb95dd4a2967d0b47/docs/design/column-masking-scoping.md) | Regex on result names, plus value patterns. No SQL parser. | `SELECT email AS e` "defeats name matching by construction". [Value detection is best effort](https://github.com/FreePeak/db-mcp-server/blob/bc2c8e272b453656fb5b124bb95dd4a2967d0b47/docs/governance.md). |
| [`benborla/mcp-server-mysql`](https://github.com/benborla/mcp-server-mysql/blob/b9c714e182422b9f18437242b80cf003adf1c7ea/docs/PII-REDACTION.md) | Result mask. It also refuses `SELECT *` and each reference to a matched column, in all clauses. | Numeric values pass through. The [reference check allows the query when the parser fails](https://github.com/benborla/mcp-server-mysql/blob/b9c714e182422b9f18437242b80cf003adf1c7ea/src/db/utils.ts). |
| [`guillermoBallester/isthmus`](https://github.com/guillermoBallester/isthmus/blob/40675696f1b6ae133d2f6902b013f66b08586728/internal/core/domain/alias.go) | Result mask by name. It uses `pg_query` to follow simple aliases. | The code comment says that it skips expressions and is "fail-open" on a parse error. |
| [`ruminaider/sanitized-db-mcp`](https://github.com/ruminaider/sanitized-db-mcp/blob/876c931b19108aa9632e0b79c26a0612152d5937/README.md) | Allowlist. It rewrites hidden columns to placeholders. It refuses them in filters, joins, sorts, groups, and subqueries. It also has a function allowlist. | PostgreSQL only. |
| [Bytebase](https://docs.bytebase.com/security/data-masking/overview) (not open for all editions) | Masks follow views and expressions. It refuses a query that reads a masked column in `WHERE`, `JOIN ON`, or `HAVING`. | The page does not name `ORDER BY` or `GROUP BY`. |

Fixed operations are the other model:

- MCP Toolbox has `postgres-sql`, which runs a predefined statement. Its parameters cannot replace column names or table names ([docs](https://github.com/googleapis/mcp-toolbox/blob/83db5e3713904dca2aaea46bd75a50f6faa5f607/docs/en/integrations/postgres/tools/postgres-sql.md)).
- Toolbox also has `postgres-execute-sql` for free SQL. Its docs say not to use it for production agents ([docs](https://github.com/googleapis/mcp-toolbox/blob/83db5e3713904dca2aaea46bd75a50f6faa5f607/docs/en/integrations/postgres/tools/postgres-execute-sql.md)).
- DBHub custom tools expose specific operations "without granting broad SQL access" ([docs](https://github.com/bytebase/dbhub/blob/e78fd5af6b4261a7ef23a023eaeebdf9cee9ee90/docs/docs/tools/custom-tools.mdx)).
- **Inference:** a fixed operation that filters on a sensitive field has the same inference problem as free SQL.

## Masking proxies

- ProxySQL rewrites the query text with regex rules. Its redaction example changes `SELECT ssn` to `SELECT "REDACTED" AS ssn` ([docs](https://proxysql.com/documentation/query-rewrite)). **Inference:** a text rule does not match `SELECT *`, because the text has no column name.
- Apache ShardingSphere masks the data that the database returns ([docs](https://github.com/apache/shardingsphere/blob/master/docs/document/content/features/mask/_index.en.md)). It supports only string columns ([limits](https://github.com/apache/shardingsphere/blob/master/docs/document/content/features/mask/limitations.en.md)).
- The hoop.dev gateway reads the result stream and detects sensitive values by content ([docs](https://hoop.dev/docs/learn/features/live-data-masking)). **Inference:** a function that changes the format of a value, for example an encoding, can hide the value from this type of detection.

## PostgreSQL

### Column privileges

- A query needs the `SELECT` privilege on each column that it uses ([SELECT](https://www.postgresql.org/docs/current/sql-select.html)). This rule covers filters and sorts, not only the result.
- The parser also marks the columns of a `USING` join for the privilege check ([`parse_clause.c`](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/parser/parse_clause.c)).
- A table-level grant is not reduced by a later column-level revoke ([GRANT](https://www.postgresql.org/docs/current/sql-grant.html)). The role needs column grants only.
- The result is an error, not a mask. **Inference:** `SELECT *` also fails.
- `pg_stats` holds common values and histogram bounds ([docs](https://www.postgresql.org/docs/current/view-pg-stats.html)). Its definition filters with `has_column_privilege` ([source](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/catalog/system_views.sql)). **Inference:** if the role of db-mcp can read the real column, free SQL on `pg_stats` leaks values.

### Views

- By default, a view reads its tables with the privileges of the view owner ([CREATE VIEW](https://www.postgresql.org/docs/current/sql-createview.html)). A role can thus read a masked view without access to the table.
- `security_barrier` protects hidden rows from functions in the client's query. Without it, a client function can receive values before the filter of the view ([Rules and Privileges](https://www.postgresql.org/docs/current/rules-privileges.html)).
- The same page says that views can hide columns. `security_barrier` is for hidden rows.
- The page also names limits of `security_barrier`: query plans, run time, and optimizer statistics can still leak facts.

### PostgreSQL Anonymizer

- It rewrites the query when PostgreSQL analyzes it. The masked role reads the table through a masking subquery ([dynamic masking](https://postgresql-anonymizer.readthedocs.io/en/latest/dynamic_masking/)). **Inference:** filters, sorts, and joins see only masks.
- Masked roles cannot use `EXPLAIN`, column privileges, or `SECURITY INVOKER` views (same page).
- Rules on a table do not apply through a view. The view needs its own rules ([rules](https://postgresql-anonymizer.readthedocs.io/en/latest/declare_masking_rules/)).
- It is a server extension. It needs installation and a masked role. **Inference:** this is more setup than a tool that only connects.

### Error messages

- "Most casting functions include their input values in the error messages they produce" ([Rules and Privileges](https://www.postgresql.org/docs/current/rules-privileges.html)). A cast of a text field to a number can thus show the real value.
- For a duplicate key, PostgreSQL hides the key values when the role cannot read those columns ([`genam.c`](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/access/index/genam.c)). **Inference:** this does not help when the role of db-mcp can read them.

## MySQL

### Column privileges and views

- MySQL grants `SELECT` on single columns ([GRANT](https://dev.mysql.com/doc/refman/8.4/en/grant.html)). Statements that read column values need the privilege, for example in the `WHERE` clause of `UPDATE` ([privileges](https://dev.mysql.com/doc/refman/8.4/en/privileges-provided.html)). This research did not test a filter in `SELECT`.
- A view uses definer privileges by default ([stored object security](https://dev.mysql.com/doc/refman/8.4/en/stored-objects-security.html)).
- `COLUMN_STATISTICS` shows histograms of each column for which the user has some privilege ([docs](https://dev.mysql.com/doc/refman/8.4/en/information-schema-column-statistics-table.html)). A histogram holds column values ([statistics](https://dev.mysql.com/doc/refman/8.4/en/optimizer-statistics.html)).

### Data masking

- The masking component of MySQL 8.4 is part of the commercial Enterprise Edition ([docs](https://dev.mysql.com/doc/refman/8.4/en/data-masking.html)). It gives functions such as `mask_inner()` and `gen_rnd_email()` ([functions](https://dev.mysql.com/doc/refman/8.4/en/data-masking-component-functions.html)). **Inference:** a view or a query must call them.
- MySQL 9.7 documents mask policies on columns, also only in Enterprise Edition ([docs](https://dev.mysql.com/doc/refman/9.7/en/data-masking-dynamic-policies.html)).
- The server replaces each reference to a masked column with the policy expression during name resolution ([policy use](https://dev.mysql.com/doc/refman/9.7/en/data-masking-policy-usage.html)). **Inference:** filters and sorts see only the mask. The page does not say this directly.
- A policy cannot protect an indexed column, a column with a histogram, or a column in a `CHECK` constraint (same page). **Inference:** many email and identifier columns have an index, so this limit is large.

### Error messages

Message templates include values, for example `Incorrect %s value: '%s' for column '%s'` and `Duplicate entry '%s' for key '%s'` ([message file](https://github.com/mysql/mysql-server/blob/8.4/share/messages_to_clients.txt)). This research did not test which `SELECT` queries cause them.

## SQLite

SQLite is a library that opens a file, and it has no `GRANT` statement. Its tool for field limits is the authorizer, a callback in the process that opens the database.

- The callback runs for each column read during statement preparation. `SQLITE_IGNORE` puts `NULL` in place of the column. `SQLITE_DENY` stops the statement ([docs](https://www.sqlite.org/c3ref/set_authorizer.html)).
- **Test:** with `SQLITE_IGNORE`, filters, sorts, aggregates, subqueries, and views also saw `NULL`.
- **Test:** the callback names the real table and column behind a view. It also gives the name of the view.
- SQLite checks the expression of a generated column when it parses the schema, not when a query reads the column (same docs). **Test:** a generated column returned a value computed from a denied column. The user must thus mark generated columns too.
- The application must keep the callback active during `sqlite3_step()`, because SQLite can prepare the statement again (same docs).
- `sqlite_stat4` can hold samples of indexed values ([file format](https://www.sqlite.org/fileformat2.html)).

### Known gaps in the authorizer

- [CVE-2026-119377](https://nvd.nist.gov/vuln/detail/CVE-2026-119377) describes denied columns that a client can read through the `USING` column of a `RIGHT` or `FULL JOIN`. It lists versions before 3.54.0. The [bug report](https://sqlite.org/bugs/info/2026-07-05T08:15:45Z) has the details.
- A later fix calls the authorizer for columns that `USING` and `NATURAL JOIN` compare. Before the fix, a client could test guesses ([commit of 2026-12-20](https://github.com/sqlite/sqlite/commit/1f7aae0fce73958fcd6392681c720fc0dcd56466)). [Version 3.55.0](https://www.sqlite.org/changes.html) is from 2026-12-07, so it does not have this fix.
- **Test:** in 3.54.1 and 3.55.0, a `USING` join matched on the real value of a denied column, with no callback for that column. One form of `FULL JOIN` also returned the real values.
- **Test:** the development branch of 2027-01-01 (3.56.0) blocked each of these queries.

## How clients infer a masked value

| Method | How it works | Evidence |
|---|---|---|
| Filter | The client guesses a value or a range and counts the rows. | [SQL Server docs](https://learn.microsoft.com/en-us/sql/relational-databases/security/dynamic-data-masking?view=sql-server-ver17) show a salary search. **Test:** 27 queries gave a 3-digit value. |
| Join | The client joins the field to its own list of guesses. One query tests the full list. | **Test** with the SQLite gap above. |
| Sort | The order of the rows shows the order of the real values. | **Inference** |
| Aggregate | `COUNT`, `MIN`, `MAX`, or a `GROUP BY` shows values or frequencies. | **Inference** |
| `CASE` in the result | The result has a flag that depends on the field, not the field. | **Inference** |
| Error | A cast puts the value in the error text. | [PostgreSQL docs](https://www.postgresql.org/docs/current/rules-privileges.html) |
| Plan, time, or statistics | The plan or the run time depends on the data. | [PostgreSQL docs](https://www.postgresql.org/docs/current/rules-privileges.html) |
| Write, then read | The client copies the field to an open column and reads that column. | **Inference** for result masks. SQL Server [writes the mask](https://learn.microsoft.com/en-us/sql/relational-databases/security/dynamic-data-masking?view=sql-server-ver17) instead. |

The Microsoft page says that masks do not protect against users who run ad hoc queries with the intent to infer data. SQL Server masks each expression that reads a masked column, and the filter still leaks.

The type of mask also matters:

- **Random noise:** a client can request the value many times and use `AVG()` ([Anonymizer docs](https://postgresql-anonymizer.readthedocs.io/en/latest/masking_functions/)).
- **Hash or stable fake value:** a client that can call the function can compare guesses. Anonymizer thus blocks direct calls of these functions for masked roles ([security page](https://postgresql-anonymizer.readthedocs.io/en/latest/SECURITY/)). **Inference:** a stable value also shows which rows are equal.
- **Partial mask:** the visible part is real data. It makes the set of guesses smaller (**inference**).
- **Constant or `NULL`:** it gives no information about a non-null value. If the mask keeps real nulls, it still shows which rows are null (**inference**).

## Which features name the source of a result column

### Engine metadata

| Case | PostgreSQL | MySQL | SQLite |
|---|---|---|---|
| Feature | Table OID and column number in [`RowDescription`](https://www.postgresql.org/docs/current/protocol-message-formats.html) | `org_table` and `org_name` in the [column definition](https://dev.mysql.com/doc/dev/mysql-server/latest/page_protocol_com_query_response_text_resultset_column_definition.html) | [`sqlite3_column_origin_name()`](https://www.sqlite.org/c3ref/column_database_name.html) and related functions |
| Alias | Source | [Source](https://dev.mysql.com/doc/c-api/8.4/en/c-api-data-structures.html) | Source |
| Expression | Zero | Empty | `NULL` |
| View | [The view, not the table](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/parser/parse_target.c) | The view, in `org_table` | The table (**test**) |
| Subquery in `FROM` | Source (same file) | The base table, in `org_table` | Source (**test**) |
| CTE | Source, if not recursive (same file) | Not verified | Source, if not recursive (**test**) |
| `UNION` | Zero (**inference** from [`analyze.c`](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/parser/analyze.c)) | Empty table name | **First branch only (test)** |
| Columns in filters, sorts, and joins | Not reported | Not reported | Not reported. The authorizer reports them, with the gaps above. |

Three facts are important for a design:

- An empty source is not proof that the field is safe. It can be an expression on a sensitive field.
- SQLite can give a wrong safe answer. **Test:** `SELECT name FROM u UNION ALL SELECT ssn FROM u` reported only `name`.
- The SQLite functions exist only when the build has `SQLITE_ENABLE_COLUMN_METADATA` ([docs](https://www.sqlite.org/c3ref/column_database_name.html)). A project must check its SQLite library.

### Parsers

| Parser | Languages | Engines | What it gives |
|---|---|---|---|
| [libpg_query](https://github.com/pganalyze/libpg_query) | C, with wrappers for Go, Rust, Node, Python, and Ruby | PostgreSQL only | The parse tree of the real PostgreSQL parser. It has no schema, so the caller resolves `*`, aliases, and views (**inference**). |
| [SQLGlot](https://github.com/tobymao/sqlglot) | Python | All three | [Column lineage](https://github.com/tobymao/sqlglot/blob/main/sqlglot/lineage.py) with a schema. The README says that the parser is lenient and is not a validator. |
| [Polyglot](https://github.com/tobilg/polyglot) | Rust, TypeScript (WASM), Python, Go, C | All three | The README lists column lineage. This research did not test it. |
| [Apache Calcite](https://github.com/apache/calcite/blob/main/core/src/main/java/org/apache/calcite/rel/metadata/RelMetadataQuery.java) | Java | Not verified per engine | `getColumnOrigins()` gives a set of origins. It gives null when it cannot find them, and an empty set when there are none. |
| [SQLLineage](https://github.com/reata/sqllineage) | Python | Dialects through its parser | Column lineage. It needs metadata to expand `*`. |
| [node-sql-parser](https://github.com/taozhi8833998/node-sql-parser) | JavaScript | All three | A list of visited columns. It does not resolve tables. |
| [JSqlParser](https://github.com/JSQLParser/JSqlParser) | Java | All three | A parse tree. This research did not find lineage in the README. |
| [sqlparser-rs](https://github.com/apache/datafusion-sqlparser-rs) | Rust | Not verified per engine | Syntax only. The README says that it avoids semantic analysis. |

Parser tests found these points:

- SQLGlot lineage found the source in expressions, aggregates, CTEs, scalar subqueries, and both branches of a `UNION`.
- SQLGlot lineage did not report columns in `WHERE`, `ORDER BY`, or `USING`. It explains the result only. After its `qualify` step, the tree did show the `USING` columns.
- SQLGlot with the PostgreSQL dialect did not link a whole-row value, for example `SELECT u FROM u` or `to_jsonb(u)`, to the columns of `u`. The leaf had no column name from the schema.
- SQLGlot treated an unknown view as a table. It did not report an error in the test.
- node-sql-parser did not list the column in `USING (ssn)`. In libpg_query, `usingClause` is a list of names, not of column references. A check that reads only column references misses it.

**Inference:** a parser that is not the parser of the engine can read a query in a different way than the engine. A design that depends on it must refuse each query that it cannot fully resolve.

## Facts for the discussion of free SQL and fixed operations

| Question | Free SQL | Fixed operations |
|---|---|---|
| What must the limit understand? | Each SQL form of each engine, with views and functions | The fields and filters that db-mcp accepts |
| Is an alias or an expression a bypass? | Yes, for a limit on result names | No, if the operation does not accept them |
| Can a filter leak a value? | Yes, if the filter reads the real value | Yes, if the operation accepts a filter or a sort on a sensitive field |
| Can an error leak a value? | Yes, if db-mcp passes the error text | Less often, because the client controls fewer expressions |
| What can the client ask? | All that the engine supports | Only what the operations support |
| Does it extend to NoSQL? | No, each engine needs new analysis | The operation model can stay the same |

All cells in this table are **inference** from the sections above.

These layers can work together (**inference**):

- A role or a view keeps the real column out of reach of the connection. This layer does not depend on SQL analysis in db-mcp. It needs setup in the database, and SQLite has no roles.
- The SQLite authorizer also needs no SQL analysis in db-mcp, but the gaps above need a separate check or a fixed version.
- A check that refuses sensitive columns in all clauses stops most inference.
- A mask on the result gives the agent a usable value.

## What this research did not verify

- It ran no PostgreSQL or MySQL server. The facts for these engines come from docs and source code.
- The PostgreSQL result for `UNION` comes from a reading of the source code.
- The effect of Anonymizer and MySQL mask policies on filters is an inference. The docs describe the replacement, not each clause.
- MySQL: the `org_name` value for view columns and CTEs, the privilege check for `USING`, and the errors that a `SELECT` can cause.
- The masking functions of a given MCP server were read, not run.
- It did not examine timing attacks.

## Test details

- SQLite 3.54.1 (system library), 3.55.0 (official amalgamation), and the development branch at commit `6f969cc9a2cc`. Each test used an in-memory database with invented rows.
- SQLGlot 30.41.0, pglast 8.9 (a Python wrapper of libpg_query), and node-sql-parser 5.4.0.
- The value search used `count(*)` with a `LIKE` prefix on a field with the digits `482`, and tried the digits 0 to 9 at each position.

The queries below have a sensitive column `u.ssn`. They show the result with `SQLITE_IGNORE` in 3.54.1:

```sql
SELECT upper(ssn) || '' FROM u;         -- NULL in each row
SELECT id FROM u WHERE ssn = '222';     -- no rows
SELECT max(ssn), count(DISTINCT ssn) FROM u;  -- NULL, 0
SELECT s2 FROM v;                       -- NULL in each row; v renames ssn to s2
WITH g(ssn) AS (VALUES ('111'), ('222'))
SELECT g.ssn, id FROM u JOIN g USING (ssn);   -- real matches: the gap
```
