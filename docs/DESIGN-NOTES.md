# ScaleGuard: design notes

An Agent Skill (a written workflow plus reference guides) with two zero-dependency scripts: a static scanner for scalability leads and a connection-budget calculator.

## In short

The classic symptom is: every endpoint is slow at peak, but the database looks idle. That is usually requests queueing for a connection in an undersized app-side pool that background jobs also use. ScaleGuard scans a repo for the code patterns behind that (pool config, duplicate Prisma clients, queries in loops, transactions that wait on the network) and does the pool arithmetic with Prisma's default formula and Little's law. It reports leads with file and line evidence, not verdicts, and an AI coding agent or an engineer verifies each one.

## Architecture

```mermaid
flowchart LR
  n_agent["AI coding agent<br/>verifies leads, writes report"]
  n_skill["SKILL.md<br/>10-step workflow, safety rules"]
  n_refs["11 reference guides<br/>loaded per layer, on demand"]
  n_cli["bin/cli.mjs<br/>install, scan, budget"]
  n_scan["scan-repo.mjs<br/>regex + bracket matching"]
  n_repo["Target repo<br/>code, schema.prisma, env, infra"]
  n_budget["conn-budget.mjs<br/>pool total, Little's law"]
  n_ci["CI / PR check<br/>exit 0, 1 or 2"]
  n_git["git<br/>merge-base, diff -U0"]
  n_agent -->|"loads"| n_skill
  n_skill -->|"step 6"| n_refs
  n_agent -->|"step 4"| n_scan
  n_cli -->|"spawns"| n_scan
  n_cli -->|"spawns"| n_budget
  n_scan -->|"reads only"| n_repo
  n_scan -->|"--from-scan"| n_budget
  n_scan -->|"--fail-on"| n_ci
  n_scan -->|"--changed-since"| n_git
  classDef key stroke-width:2px;
  class n_scan,n_budget key;
  classDef ext stroke-dasharray:4 3;
  class n_agent,n_repo,n_ci,n_git ext;
```

Two ways in: an AI agent follows `SKILL.md`, or a person or CI runs the CLI. Both end at the same two scripts, and the scanner's JSON can feed the budget calculator.

## How `scale-guard scan <repo>` runs

1. `bin/cli.mjs` spawns `scan-repo.mjs` as a child process and passes its exit code through.
2. `walk()` lists files iteratively, skipping `node_modules`-style and dot directories.
3. `scanPrismaSchema()` reads the provider and URL (redacted if literal) and scores each model for growth: a tenant-id column scores 2, a `createdAt`-style column 1.
4. For each code file it skips tests, files over 1.5 MB and minified files, then runs `scanSource()`. Dockerfiles, Procfiles, YAML and `package.json` go to `scanInfraFile()`.
5. Queue workers are resolved with `analyzeDbUse()`: it finds the processor function and follows imports up to two hops to decide whether the worker touches the database.
6. With `--changed-since`, `changedLines()` asks git for the changed lines and keeps only hits on those lines. The whole repo is still scanned.
7. Each hit gets a severity and a deployable (for example `apps/api`), then the list is sorted and rendered as Markdown or JSON. `--fail-on` sets the exit code.
8. `budget` parses `--tier` specs, optionally fills worker and client counts from scan JSON, then runs `computeBudget()`.

## Libraries

| Library | Used for |
| --- | --- |
| `node:fs, node:path` | Reading and walking the repo; copying the skill on install. |
| `node:child_process` | `execFileSync('git', …)` in PR mode; `spawnSync` in the CLI. |
| `node:util parseArgs` | Flag parsing with no dependency. |
| `node:test, node:assert` | The whole test suite. There is no linter, bundler or TypeScript. |
| `(none)` | `package.json` has no dependencies and no devDependencies. |

## Design decisions and trade-offs

### Regular expressions and bracket matching, no AST

`scanSource()` runs regexes; `matchClose()` and `splitArgs()` skip strings and comments to find call bodies.

**Trade-off:** Zero dependencies and it tolerates any TS/JS dialect. No scope or type information, so false positives and negatives are expected.

### Leads, not findings

Every hit carries file, line and a redacted excerpt, and the workflow requires confirming it against pool metrics or connection counts.

**Trade-off:** Honest about static analysis. It needs a human or agent to finish the job.

### A database call is recognised by name

Three shapes: a chain ending in an ORM operation (`a.b.findMany(`), a pool/client/db receiver with `.query`, or `$queryRaw`.

**Trade-off:** Simple and fast. Unusual names are missed and a non-database `x.y.create(` can match.

### Severity is a fixed table, grouped per deployable

`severityOf()` maps each kind to a level; paths under scripts or seeds drop one level. `deployable()` groups by `apps/<x>`, `packages/<x>` and so on.

**Trade-off:** Predictable ranking. A worker's concurrency counts against the pool of the process it runs in, so grouping matters.

### PR mode filters after scanning

`git merge-base`, then `git diff -U0`, parsing hunk headers into line sets.

**Trade-off:** Wrapping an existing, unchanged query in a new loop may not be reported, because the hit line is the query.

### Secrets never reach the output

`redact()` masks URL credentials and `password|secret|token=` values. Env files yield only key names and three booleans. Real `.env` files need `--include-env`.

**Trade-off:** Safe to paste into a chat or a PR. Less detail for debugging.

### Suppression by comment

`scale-guard-ignore[: reason]` on the same or previous line moves a hit to an ignored list.

**Trade-off:** Infra-file hits cannot be suppressed.

### Workers warn, they do not add to the total

The budget warns when worker concurrency meets or exceeds the pool size.

**Trade-off:** Conservative, but it leaves the reader to do that sum.

## The connection-budget maths

- Physical cores = given value, else `max(1, floor(vcpus / 2))`.
- Pool per process = given value, else Prisma's default `physical × 2 + 1`.
- Tier total = `replicas × procs × pool × clients`. Grand total = sum of tiers + reserved.
- Usable = `floor(max_connections × (1 − headroom))`, headroom 25% by default.
- Verdict: fits if grand ≤ usable; tight if grand ≤ `max_connections`; otherwise over.
- Little's law: average busy connections = `qps × hold_ms / 1000`. Burst = average × 3.

## Worked example

- 3 API replicas with 4 vCPUs each, 150 queries/s, 6 ms hold, `max_connections` 90, 10 reserved.
- Physical = 2, so pool = 5. Total = 3 × 5 = 15. Grand = 15 + 10 = 25.
- Usable = floor(90 × 0.75) = 67. 25 ≤ 67, so it fits.
- Average busy = 150 × 6 / 1000 = 0.9. Burst = 2.7.
- Largest uniform pool = floor((67 − 10) / 3) = 19 per process.

## What the scanner detects

- Pool settings, `new PrismaClient(` instances, Prisma `$extends` query hooks.
- Interactive transactions, and those with external I/O inside (`fetch`, axios, email).
- Queries inside loops or `.map` / `.forEach` callbacks, flagged as parallel or batched where it can tell.
- `findMany` with no `take`, user-controlled `take` without a clamp, in-memory sort after a query.
- Queue workers and their concurrency, scheduled jobs, socket handlers that query directly.
- Redis `KEYS`, ioredis without a command timeout, client polling, and the process model (pm2, cluster, Docker CMD, k8s replicas).

## Numbers

- **Scanner:** 1,307 lines
- **Budget script:** 253 lines
- **Tests:** 50, all passing
- **Reference guides:** 11 (8 layers + 3 workflow)
- **Eval scenarios:** 14 written, 3 machine-readable
- **CI:** Node 18, 20, 22; provenance-signed release

## Design FAQ

### Why static analysis and not runtime profiling?

The skill assumes no production access. A static scan is read-only and runs in CI or inside an agent. Its output is leads, and the workflow requires confirming each with pool metrics or connection counts.

### What is connection-pool exhaustion?

Every connection in the app's pool is busy, so new requests wait before any SQL runs, while the database itself looks calm. Prisma fails with error P2024 after `pool_timeout` (10 s by default); shorter waits show only as latency.

### Why Little's law?

Busy connections ≈ arrival rate × hold time gives the demand side; replicas × pool gives supply. Hold time is not statement time: it includes round trips and whole interactive transactions. The ×3 burst is a margin, not a model.

### What is the N+1 problem and how do you detect it?

One query per parent row. The scanner flags a database call inside a loop or callback body, at high severity unless it looks like batched pagination. Fixes are `include`, `in:` batching or a DataLoader.

### Why are long transactions dangerous?

`$transaction(async …)` pins one connection for the whole callback. If the callback calls an external API, that connection is held across the network wait. The scanner raises severity when it sees external I/O inside.

### How do you handle false positives?

They are expected by design. Mitigations: bounded-`findMany` exclusions, a batched-pagination label, downgraded script paths, skipping tests and minified files, and the `scale-guard-ignore` comment.

### Does PgBouncer make the budget unnecessary?

No. Every process still needs counting. The reference guide lists transaction-mode cautions (prepared statements, session state, advisory locks). The scanner only reports whether `pgbouncer=true` is in a URL.

### Why is Prisma's default pool risky?

`physical_cpus × 2 + 1` gives 5 on a 4-vCPU box, per process and per client. Job concurrency alone can exceed that, and the CPU count seen inside a container can be wrong. The tool says to set `connection_limit` explicitly.

## Known limitations

- It does not parse code into an AST.
- Worker and scheduled-job concurrency are not added into the connection total; the tool only warns.
- The default-pool formula applies to Prisma 6 and earlier. For v7 or driver adapters the tool only warns.
- The evaluation scenarios are scored by hand against a rubric. There is no automated harness.
- No AST, so aliasing, re-exports, tsconfig path aliases and dependency-injected methods are mostly unresolved.
- `physical = vcpus / 2` is an assumption.
- No SARIF output, PR annotations or config file.
- `replicas` and `procs` are never derived automatically from the process-model hits.

---

Written from the source code as it stood on 26 November 2026.
