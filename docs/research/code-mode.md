# Code mode for MCP servers, and what it changes for db-mcp

Research for [How the agent asks for data](https://github.com/a1exk-dev/db-mcp/issues/7). Date of the sources: 2027-01-01.

This document gives facts and a comparison. It does not select an approach. It uses, and does not repeat, the [research on field limits in SQL](https://github.com/a1exk-dev/db-mcp/blob/research/sql-field-restriction/docs/research/sql-field-restriction.md).

## Summary

- **Code mode is a way to call an API, not a query form.** The model writes a script. The script calls typed functions, and only its output goes back to the model.
- **The sandbox does not enforce field rules.** The API behind the functions does. The agent of db-mcp can call the API directly, so the API must check each call with or without code mode.
- **If the sandbox holds real values of a sensitive field, the code can leak them.** In a test, one line of code got past an output filter. If the API masks the values first, the sandbox has nothing to leak.
- **The large token savings come from many tools or large results.** db-mcp has few tools, so only the second benefit applies.
- **Code can do joins, windows, and recursion on masked rows.** The cost is more moved rows, more memory, and no common snapshot between queries.
- **Code mode works with any MCP client and any model** when the server offers it as a plain tool. The Anthropic API feature is different: it needs Claude.
- **Small models: the evidence is mixed.** Two small independent tests favor code mode for Qwen3.5-9B. A vendor test shows a loss for Qwen3.8-27B, where an independent test shows a small gain. For a full query, Qwen models write better SQL than Python.
- **No source compares SQL, a JSON query, and code mode on the same model.**

How to read the claims:

- A link marks a sourced fact.
- **Inference** marks a conclusion of this research.
- **Test** marks something that this research ran. The last section gives the details.

## What code mode is

| Form | Where the code runs | What the model sees | What it needs |
|---|---|---|---|
| [Cloudflare, client side](https://blog.cloudflare.com/code-mode/) (2025-09) | A sandbox of the agent application | One tool, plus a TypeScript API made from the MCP tools | A client with a sandbox |
| [Cloudflare, server side](https://blog.cloudflare.com/code-mode-mcp/) (2026-02) | A sandbox of the MCP server | `search()` and `execute()`, each with one `code` string | Nothing special. The post says "no modifications needed on the agent side". |
| [Anthropic, code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp) (2025-11) | An execution environment of the agent | Tool files that the agent reads when it needs them | A client with code execution |
| [Anthropic, programmatic tool calling](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling) | A container of Anthropic | Python functions | The Claude API and a supported model. It excludes tools from the MCP connector. |
| [Pydantic AI](https://pydantic.dev/models/codemode/) | Monty, a Python interpreter in the agent application | One `run_code` tool | The Pydantic AI harness |

This is the server-side form. The function `db.readRows` is an invented example:

```js
async () => {
  const orders = await db.readRows({ database: "shop", table: "orders", fields: ["customer_id", "total"] });
  const sums = {};
  for (const o of orders) sums[o.customer_id] = (sums[o.customer_id] ?? 0) + o.total;
  return Object.entries(sums).sort((a, b) => b[1] - a[1]).slice(0, 5);
}
```

### Measured benefits and their conditions

All rows except the last are vendor claims.

| Claim | Condition |
|---|---|
| [99.9% fewer input tokens](https://blog.cloudflare.com/code-mode-mcp/) | An API with more than 2,500 endpoints |
| [150,000 tokens down to 2,000](https://www.anthropic.com/engineering/code-execution-with-mcp) | An example with many tool definitions, not a benchmark |
| [38% fewer billed input tokens, same accuracy](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling) | A benchmark with 75 tools |
| [8% higher cost, same score](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling) | One or two sequential calls in each turn |
| [51% and 65% fewer input tokens](https://github.com/samir-aitabbou/code-mode-bench/blob/6b3b1f7e12d5d5ca692994824745b6d0d951f05e/REPORT.md) (independent) | Two data-heavy tasks on SQLite, 12 tools, Qwen3.5-9B |

### A server with few tools

- Anthropic calls a small number of calls with small responses a [weak fit](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling).
- Cloudflare writes that [ten tools are "fine"](https://github.com/cloudflare/agents/blob/fbd9085aff570108904bda1c131216f8ab01bd2b/docs/codemode/index.md) without code mode.
- The independent SQLite test found [no gain in success on single lookups](https://github.com/samir-aitabbou/code-mode-bench/blob/6b3b1f7e12d5d5ca692994824745b6d0d951f05e/REPORT.md). The gain came from tasks that move many rows.
- **Inference:** db-mcp gets no large saving on tool definitions. It gets a saving when an agent reads many rows to compute a small answer. A query that aggregates in the database gives the same saving without code.

## Where the trust boundary is

In the Cloudflare server, the code never receives the token. A proxy outside the sandbox [adds the token to each request](https://github.com/cloudflare/mcp/blob/de399e914d141a28736227d182f096e67e979a4f/src/tools/execute.ts). In the client-side form, the [agent supervisor holds the keys](https://blog.cloudflare.com/code-mode/). The service behind the call still decides what the token permits.

Monty states the limit clearly. It guarantees that the code reaches nothing that the host did not give it. It [cannot guarantee that the given function is safe](https://pydantic.dev/docs/monty/concepts/security/).

For db-mcp, the place of the sandbox changes the risk. All cells are **inference**:

| Place of the sandbox | What the sandbox protects | New risk | Benefit |
|---|---|---|---|
| None. The agent writes a script that calls the API. | Nothing | None. The agent can do this now. | Code over results, with no sandbox to maintain. The agent needs API docs and the agent token. |
| In the MCP, beside the agent | Little. The agent already runs code on this machine. | Setup on each developer machine | Works for clients with no shell |
| In the self-hosted API | The credentials and the other databases, from agent code | A sandbox escape reaches the process or the host that holds credentials | Rows do not cross the network to the agent |

In each row, the same API check decides on each field.

## Sandbox options

| Option | What its docs say about untrusted code | Limits | Status | Platforms and setup |
|---|---|---|---|---|
| `node:vm` | "[not a security mechanism](https://nodejs.org/api/vm.html). Do not use it to run untrusted code." | Timeout only | Part of Node | None |
| [workerd](https://github.com/cloudflare/workerd/blob/8163594ee5ed57aa893f56ef5609473600e993f0/README.md) | "not a hardened sandbox". Run possibly malicious code in a virtual machine or another secure sandbox. | Optional limits for loaded Workers | Active. Dynamic Workers are experimental. | Linux, macOS, Windows x64. One binary. |
| [isolated-vm](https://github.com/laverdet/isolated-vm/blob/ce1a2e6b86526a37b2681e3f3d52e55bf6ecaf36/README.md) | It "does not automatically make your application safe". Keep it in a different process than critical parts. | Time. Memory is "a guideline": an attacker can use 2 to 3 times the limit. | Maintenance mode. Version 7.0.3 is from 2026-12. | Native addon. [Prebuilt files](https://tanstack.com/ai/latest/docs/code-mode/code-mode-isolates) for most platforms. |
| [QuickJS in WASM](https://github.com/justjake/quickjs-emscripten) | Made to evaluate untrusted code, but "has not been audited" | Memory and interrupt | One maintainer, in free time. Version 0.32.0 is from 2026-02. | Runs where JavaScript runs. No native part. |
| [Deno](https://docs.deno.com/runtime/fundamentals/security/) | Permissions are one layer. Add OS limits and a VM for untrusted code. | No memory limit on that page | Active | [Linux, macOS, Windows](https://docs.deno.com/runtime/getting_started/installation/). One binary. |
| Pyodide in Deno | Pydantic [archived its server](https://github.com/pydantic/mcp-run-python) for this design: "no safe way" with acceptable latency | No good memory limit, by the same notice | Pyodide is active. That server is not. | Deno plus Pyodide |
| [Monty](https://pydantic.dev/docs/monty/concepts/security/) | Made for unreviewed model code. A language sandbox, not an OS sandbox. | [Memory and time](https://pydantic.dev/docs/monty/concepts/resource-limits/), both off by default | Active. Version 1.7.0 is from 2026-11. | Package for Python, JavaScript, or Rust. It runs a subset of Python. |
| [Docker container](https://docs.docker.com/engine/security/) | Only trusted users can control the daemon | [None by default](https://docs.docker.com/engine/containers/resource_constraints/). Flags set CPU and memory. | Active | The API needs access to the container engine. |
| [gVisor](https://gvisor.dev/docs/) | Gives each sandbox its own application kernel, to lower the escape risk | The limits of the container | Active | [Linux only](https://gvisor.dev/docs/user_guide/install/) |

**Test:** QuickJS in WASM stopped an endless loop after 506 ms with a limit of 500 ms. It also stopped code that went past 8 MiB. The code had no `fetch`, `process`, or `require`.

**Inference:** no option is a complete boundary by its own docs. A self-hosted API that runs agent code needs a second layer, for example a separate process or container without credentials.

## Data exposure

| What the sandbox gets | What the code can do |
|---|---|
| Real values, with a filter on the output | Leak them. The code can encode, split, count, or compare values. |
| Masked values and fixture values only | Compute on the masks. It learns only what the masks show. |

**Test:** an output filter replaced email addresses with `[EMAIL]`.

```js
rows[0].email                                     // "[EMAIL]"
[...rows[0].email].map(c => c.charCodeAt(0))      // 97 110 110 64 ... the real value
rows.filter(r => r.email < "b").length            // 1: a comparison with the real value
```

With masked rows, the second line gave only the codes of `***`.

With masked rows, the result of a computation has these limits (**inference**):

- A filter, sort, or sum on a sensitive field uses the mask, so the answer differs from the real answer.
- A join on a sensitive field works only if the mask is stable. A stable mask also shows which rows are equal.
- Many permitted rows let the agent combine open fields and identify a person. Code makes this easier, but does not permit more than the API permits.

### Implementations that handle sensitive values

- **Anthropic** describes a client that replaces values with tokens, for example `[EMAIL_1]`, and restores them in the next tool call ([post](https://www.anthropic.com/engineering/code-execution-with-mcp)). The post says that this stops *accidental* exposure. It gives no source code, and it does not examine an agent that attacks the mask.
- **Cloudflare:** a search of the [codemode source and docs](https://github.com/cloudflare/agents/tree/fbd9085aff570108904bda1c131216f8ab01bd2b/packages/codemode) found no mask feature. Its runtime also [stores the arguments and results of calls](https://developers.cloudflare.com/agents/tools/codemode/how-it-works/) in a log.
- **[`neverinfamous/db-mcp`](https://github.com/neverinfamous/db-mcp)** is a SQLite MCP server with code mode on isolated-vm. Its README names no mask for fields. It is a different project with the same name.
- **[`mcp-local-sql-sandbox`](https://pypi.org/project/mcp-local-sql-sandbox/)** masks results by name and pattern after the query. It offers free SQL, not code mode. **Inference:** it has the filter problem of the earlier research.

This research found no code-mode implementation that masks each field before the sandbox gets the rows.

## Complex queries

| Need | Code on the results of simple queries | Main cost |
|---|---|---|
| Join | Yes, with a map in code | Both sets of rows move to the sandbox |
| Window function, recursion, own function | Yes | The model writes the algorithm |
| Aggregate on a large table | Only with all rows | Rows and memory. An aggregate in the database moves one row. |
| Filter with a sub-query | Yes, with two calls | Two round trips |
| One consistent view of the data | No, unless the API holds one transaction | See below |

- **Consistency:** in PostgreSQL, two `SELECT` commands [can see different data](https://www.postgresql.org/docs/current/transaction-iso.html) at the default isolation level, also in one transaction. `REPEATABLE READ` gives one snapshot, but the API must hold the transaction open while agent code runs (**inference**).
- **Size, test:** SQLite in memory got invented rows with 4 fields from JSON. 100,000 rows were 5 MB and loaded in 0.12 s. 1,000,000 rows were 51 MB and loaded in 1.3 s. A grouped window query on them took 0.3 s. The test had no network.

### Two variants

**A typed query builder in the sandbox.** [Kysely](https://kysely.dev/docs/recipes/splitting-query-building-and-execution) can build a query without a database connection. The result holds SQL, parameters, and a syntax tree. This research found no product that gives an agent Kysely or Drizzle in a sandbox for this purpose. Three facts matter:

- Kysely also compiles raw SQL from the same API.
- The agent can send any request, so the types protect nothing (**inference**).
- The API must accept a data format and check it. That format is the structured JSON query again (**inference**).

**Permitted rows in an embedded database, then free SQL.** The API loads masked rows into SQLite or DuckDB. The agent then sends any SQL to that copy.

- An AWS example loads [a 20 MB data set into DuckDB in memory](https://builder.aws.com/content/36Nf2xol4BOklP70eEk3kUPHmQs/how-can-duckdb-help-strands-agent-to-work-with-ephemeral-structured-data) and lets an agent query it. It has no field rules.
- **Test:** a window query and a recursive query ran on masked rows in SQLite. A filter on the masked field compared with `***`.
- **Inference:** this closes the filter, sort, and join leaks, because the real values are not in the copy. It also gives one SQL dialect for all engines, and it can include NoSQL rows.
- **Inference:** it fails for tables that are too large to copy. The agent also uses a different dialect than the application.
- The embedded engine is itself a place for untrusted input. DuckDB says to treat SQL [like code in Bash or Python](https://duckdb.org/docs/2.0/operations_manual/securing_duckdb/overview.html) and to use a sandbox. SQLite gives [a list of limits](https://www.sqlite.org/security.html) for untrusted SQL.

## Small and local models

### Does code mode need the provider or the client?

No, for the server-side form. The MCP offers one tool with one string. A model that can call any tool can call it. Two limits exist:

- If the client has its own code mode, the agent writes code inside code. The author of Pi reports that the double escaping is [easy for smaller models to get confused by](https://lucumr.pocoo.org/2026/10/6/codemode). Cloudflare has a [switch to turn code mode off](https://github.com/cloudflare/mcp/blob/de399e914d141a28736227d182f096e67e979a4f/README.md) for such clients.
- Programmatic tool calling [rejects a recursive schema](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling). A recursive JSON query thus works there only as a direct call.

### Code mode compared with tool calls, same model

| Source | Model | Tool calls | Code mode | Conditions |
|---|---|---|---|---|
| [SOTAAZ](https://sotaaz.com/post/codemode-small-models-en), independent, 2026-10 | Qwen3.5-4B, 4-bit | 18 of 30 | 22 of 30 | Not significant |
| Same | Qwen3.5-9B, 4-bit | 19 of 30 | 28 of 30 | p = 0.012. The output limit cut off 8 tool-call runs. |
| Same | Qwen3.8-27B, 4-bit | 26 of 30 | 30 of 30 | Not significant |
| [code-mode-bench](https://github.com/samir-aitabbou/code-mode-bench/blob/6b3b1f7e12d5d5ca692994824745b6d0d951f05e/REPORT.md), independent, 2026-11 | Qwen3.5-9B, FP8 | 5 of 6 tasks at 100%, one at 0% | 6 of 6 tasks at 100% | SQLite, 10 runs for each task, 32K context |
| [Pydantic](https://pydantic.dev/models/codemode/), vendor of a code mode, 2026-12 | Qwen3.8-27B | Score 50.5 | Score 36.4 | About 10 tasks for each benchmark, one run. One provider [adds stray characters to code](https://pydantic.dev/models/list/qwen3.8-27b/). |
| Same | Mean of 18 open-weight models | Score 59 | Score 65.3 | Code mode lowered 3 models |
| [nekko-agent](https://github.com/nekko-labs/nekko-agent/pull/5986), vendor, 2026-12 | Gemma 4 E4B | 21 of 30 | 18 of 30 | The model mostly used direct tools, also in code mode |

The results for Qwen3.8-27B point in opposite directions. The two tests used different tasks, servers, and prompts.

### SQL

These figures are execution accuracy for models without extra training:

| Model | Benchmark | SQL | Python or pandas | Source |
|---|---|---|---|---|
| Qwen2.5-Coder-1.5B / 3B / 7B / 14B | BIRD dev | 27.5 / 38.2 / 47.6 / 54.1% | | [Think2SQL](https://arxiv.org/html/2504.15077v5), academic |
| Qwen2.5-Coder-3B / 7B | Spider | 72.5 / 77.6% | | Same |
| Qwen2.5-Coder-7B | BIRD, corrected | 52.9% | 36.0% | [BIRD-Python](https://arxiv.org/html/2601.15728v2), academic |
| "Qwen3 (7B)", the name in the paper | BIRD, corrected | 61.2% | 53.2% | Same |
| Qwen3-8B | BIRD-Persona | 69.0% | 57.4% | [BIRD-Persona](https://arxiv.org/html/2611.28542), 2026-11 |

- With GPT-4o, the first study measured 54.1% on BIRD dev. BIRD is thus hard for large models too.
- Task training helps much. One study moved Qwen2.5-Coder-1.5B [from 28.4% to 67.1%](https://arxiv.org/html/2507.22478v1), with many samples for each question. A db-mcp user will not have such a model by default (**inference**).
- In the last two studies, Python does all the work on raw tables. In code mode, the code can use simple queries, so these figures are not a direct result for code mode (**inference**).

### JSON tool calls

| Model | Overall | Single turn, standard set | Multi-turn | Source |
|---|---|---|---|---|
| Qwen3-1.7B | 28.4% | 82.9% | 11.0% | [BFCL V4](https://gorilla.cs.berkeley.edu/leaderboard.html), independent, 2026-04 |
| Qwen3-4B-Instruct-2507 | 35.7% | 87.9% | 22.1% | Same |
| Qwen3-8B | 42.6% | 87.6% | 41.8% | Same |
| Qwen3.5-4B (2026-02) | 50.3% | | | [Model card](https://huggingface.co/Qwen/Qwen3.5-4B), vendor |
| Qwen3.5-9B (2026-02) | 66.1% | | | [Model card](https://huggingface.co/Qwen/Qwen3.5-9B), vendor |

- **Inference:** small models make one flat call well, and fail on long chains of calls. This agrees with the join tasks in the SOTAAZ test.
- BFCL gives no score by nesting depth. This research found no measurement of small models on a recursive query schema.
- [text2ql](https://arxiv.org/html/2609.02115) lets a model fill a JSON query that code translates to SQL. It got 84% to 91% execution accuracy. The model was gpt-4o-mini with 50 questions for each set, so it says little about local models.

### What helps weaker models

| Aid | Evidence | Limit |
|---|---|---|
| Constrained output | In [one test](https://arxiv.org/html/2609.23742), it raised valid JSON from 79-93% to 100% for 5 models of 0.6B to 4B. | It fixes the form, not the meaning. |
| No hard schema on hard tasks | In [another test](https://arxiv.org/html/2605.26128), a hard tool schema lowered correct calls of Qwen2.5-1.5B from 91.5% to 48.0%. | Models up to 3B only |
| Short definitions | **Test:** about 50 tokens for an SQL tool, 130 for code, 170 for a flat query, 530 for a recursive query. | Rough estimate, with invented definitions |
| Known return types | Without them, Qwen3.5-9B [guessed a type wrong](https://sotaaz.com/post/codemode-small-models-en). | The agent needs the schema in each form. |
| Errors that permit a retry | The [MCP spec](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) asks for errors with feedback that the model can act on. | An error text from the database can leak a value (earlier research). |

Local runtimes differ:

- **llama.cpp** converts a part of JSON Schema to a grammar. Its docs list [nested `$ref` as broken](https://github.com/ggml-org/llama.cpp/blob/af9545a50850bd6ccde01ff25f4b419139dacd29/grammars/README.md), and it skips unsupported features silently. Its [current tests](https://github.com/ggml-org/llama.cpp/blob/af9545a50850bd6ccde01ff25f4b419139dacd29/tests/test-json-schema-to-grammar.cpp) do contain a simple recursive schema.
- **vLLM** has a default that [does not enforce the argument schema](https://docs.vllm.ai/en/latest/features/tool_calling/) in `auto` mode, unless the tool sets `strict` or the operator changes a flag.
- **Ollama** enforces a schema for [structured output](https://docs.ollama.com/capabilities/structured-outputs). Its [tool page](https://docs.ollama.com/capabilities/tool-calling) does not say that it enforces tool schemas.

**Inference:** db-mcp cannot depend on the client for a valid query. The API must validate the input and explain each error. A schema constrains a JSON query, but it cannot constrain SQL or code inside a string.

## Does code mode replace the query-form decision?

| Evidence that it sits on top | Evidence that it changes the decision |
|---|---|
| The code must call a function, and that function needs an input form: JSON, SQL, or a fixed operation. | With code for the complex part, that input form can stay simple. |
| The agent can skip the sandbox and call the API. The API sees only the input form. | The agent can also write such a script now, without a product feature. |
| Cloudflare puts code mode [over an existing REST API](https://blog.cloudflare.com/code-mode-mcp/) that does its own checks. | With a masked copy, free SQL runs on the copy. The first query form then only loads rows. |
| The code cannot make a weak field check safe. | Large aggregates still need support in the input form. |

**Inference:** the evidence supports "on top". Code mode changes how much the query form must express, not who enforces the field rules.

### The candidates with and without code mode

Cells without a link are **inference**, from this document and the earlier research.

| Question | Structured JSON query | Limited SQL through a parser | Free SQL on protected views | Simple query plus code mode | Free SQL on a masked copy |
|---|---|---|---|---|---|
| Who enforces the field rules? | The translator | The parser check | The database, or the view layer | The API, in the simple query | The API, when it loads the copy |
| Can a filter leak a real value? | No, if it refuses or masks sensitive fields | Only through a gap in the check | No, if the real table is out of reach | No, with the same rule as the JSON query | No |
| Sub-queries and functions | Only what the format supports | What the check permits | All of the engine | In code | All of the embedded engine |
| Large aggregates | In the database, if supported | In the database | In the database | Weak without an aggregate in the query | Weak for large tables |
| Snapshot | One query | One query | One query | Several queries | One, if one transaction loads the copy |
| Engines | One translator for each engine | One dialect for each engine | Setup for each engine. SQLite has no roles. | As the JSON query | One loader for each engine |
| NoSQL later | The format can stay | No | No | The format can stay | Possible, if rows are flat |
| New code to run safely | None | None | None | The sandbox, if db-mcp runs the code | The embedded database |
| Any model, also small Qwen | Flat: good on single calls. Recursive: no data. | SQL: [48% on BIRD](https://arxiv.org/html/2504.15077v5) with a 7B model. Refusals need clear errors. | Same SQL skill, fewer refusals | [Mixed](#code-mode-compared-with-tool-calls-same-model) | Same SQL skill, one dialect |
| Special client or provider feature | No | No | No | No, for the server-side form | No |

### Questions that the decision needs to answer

1. Does db-mcp run agent code, or does the agent use its own shell and the API docs?
2. Must aggregates on large tables run in the database?
3. Do queries on sensitive fields fail, or run on the masks?
4. Which smallest model must work, and on which tasks? A test of the forms on that model will close the largest gap in this document.

## What this research did not verify

- It ran no model. All model results come from the sources. Most tests with small models have 10 to 30 tasks.
- It did not find the same model measured with SQL, a JSON query, and code mode. It found no data on recursive query schemas.
- It attempted no sandbox escape. The safety statements are the words of each project.
- It did not test workerd, isolated-vm, Deno, Monty, or containers, and it ran nothing on macOS or Windows.
- It ran no PostgreSQL or MySQL server. It measured no network or transaction cost.
- It did not test which local runtimes accept a recursive tool schema.
- A search found another benchmark, [in Towards Data Science](https://towardsdatascience.com/code-mode-vs-tool-calling-benchmarks-find-a-16-tool-crossover/). The site refused access, so this document uses none of its results.
- It did not search all products. A code-mode product with field masks can exist.

## Test details

The tests used Linux, Node 26.13.1, and only invented data, in a temporary directory.

- **Leak and limit tests:** quickjs-emscripten 0.32.0. The host function `read()` returned JSON rows. The time limit was 500 ms. A separate run had a memory limit of 8 MiB and ended with `out of memory`.
- **Embedded database:** `node:sqlite` with SQLite 3.54.1, in memory. The load time includes the JSON parse and one insert for each row. Each size ran one time.
- **Definition size:** the compact JSON of four invented tool definitions: 215, 536, 660, and 2,113 characters. The estimate uses 4 characters for each token, as the [Cloudflare source](https://github.com/cloudflare/agents/blob/fbd9085aff570108904bda1c131216f8ab01bd2b/packages/codemode/src/truncate.ts) does.
