# Tran Trung Dung — backend and platform engineer

I build and keep alive the server side of systems people depend on: 14+ years of backend,
realtime game servers, and the operations around them. The through-line is narrower than the
list of technologies: **I do not accept a claim about production that has no artifact behind it.**

Most of what I know came from failures, not from features. A room that leaks into another
player's session, an OOM nobody can attribute, a legacy service nobody dares to change — those
are the problems worth writing down, so most repositories here carry the command that reproduces
the problem and the number that the fix actually moved.

## What I keep working on

Four recurring problems, indexed with evidence: **[github.com/lasttoss/labs](https://github.com/lasttoss/labs)**.

- **Evidence-first debugging** — reproduce the failure, capture the artifact, classify it.
- **Change a legacy system without breaking it** — record behaviour before touching code, map what
  depends on what, and gate the merge on both.
- **AI as infrastructure, not magic** — if a team runs an agent, it must be able to attribute cost,
  cap it, and prove when the answer is wrong.
- **Correctness that blocks, not reports** — a number that cannot fail a build is decoration.

## Start here

| Repository | The problem it closes | The number |
|---|---|---|
| [labs](https://github.com/lasttoss/labs) | A portfolio that is read in ten seconds instead of seventeen repositories | 18 entries, 4 themes, every entry has a verify command |
| [agent-harness-lab](https://github.com/lasttoss/agent-harness-lab) | A team uses an AI agent it cannot inspect: no cost attribution, no budget, no proof a wrong answer is caught | repeat of a 3.7k-token prompt cached **98–99%**, **93.4% cheaper per call** on deepseek-v4.1-flash; one timestamp at the head drops cached tokens to **0** |
| [legacy-revive-lab](https://github.com/lasttoss/legacy-revive-lab) | A legacy Spring service with no tests, no maps, and no idea what breaks when a file changes | 0 → **20 golden tests**, **89.2%** line coverage with a ratchet at 0.892, endpoint→table map, changed-file impact report |
| [oom-evidence-lab](https://github.com/lasttoss/oom-evidence-lab) | An OOM every few months and nobody can prove what held the memory | **6** reproducible failure modes, **10** classification outcomes, one leak reproduced at **99.6%** of heap |

## Selected work

## Selected work — servers, harnesses and incidents

Each row is a repository with a number in it, and a command that produced the number.

| Repository | What it is | The number that matters |
|---|---|---|
| [udp-realtime-gameserver](https://github.com/lasttoss/udp-realtime-gameserver) | 30 Hz UDP game server in Go: authoritative rooms of 10, region bucketed matchmaking, HMAC signed join tickets, ghost snapshots, client-side prediction and reconciliation, Prometheus, a canvas viewer and a bot swarm, plus a Helm chart that runs it on Kubernetes | 1000 bots at a flat 30.0 snapshots/second each, tick p95 18 ms of a 33.3 ms budget |
| [nakama-go-server-kit](https://github.com/lasttoss/nakama-go-server-kit) | The part of a Nakama module that is hardest to test: a fixed-tick match loop that takes its time from an injected clock, shipped with the test kit that steps that time by hand | 95% of statements covered in one second under `-race`, and three races the tests found that a `sleep` would have hidden |
| [valkey-scale-lab](https://github.com/lasttoss/valkey-scale-lab) | A Redis (Valkey) connection incident reproduced against a real server: a client per match, the pool that replaced it, and `KEYS` against `SCAN` | 600 live matches held 500 connections (the server's ceiling) and 103 were refused; one pooled client served the same 600 with single-digit connections, and `SCAN` cut the worst round trip an unrelated client saw from ~18.7 ms to ~3.8 ms |
| [go-loadtest-swarm](https://github.com/lasttoss/go-loadtest-swarm) | The harness behind the numbers above: a YAML scenario, a latency histogram accurate to 1%, a report, and an exit code - so a load test can fail a build | p50 2ms next to a max of 1.2s in the same run, which is the pair a mean hides |
| [zinx-server](https://github.com/lasttoss/zinx-server) | TCP game server in Go (zinx) with JWT auth, MongoDB and Redis, and a chat room | the smoke test talks the raw TLV protocol, so the protocol itself is tested |
| [nakama-migration-kit](https://github.com/lasttoss/nakama-migration-kit) | PlayFab / SmartFox / GameSparks → Nakama: a resumable importer that writes the document and the record of it in one storage write, and a reconciler that compares meaning instead of bytes | 10,000 players → 47,500 documents; the second run wrote **0** and skipped all 47,500; a run killed mid-batch resumed and left **0** checkpoints behind |
| [liveops-console](https://github.com/lasttoss/liveops-console) | LiveOps control plane: versioned remote config with rollback, an audit trail the database refuses to let you edit, and a scheduled worker that produces one effect under concurrent workers | **55.7%** statement coverage against a real PostgreSQL; every concurrency claim is asserted by a test, not described |
| [rtc-media-bench](https://github.com/lasttoss/rtc-media-bench) | WebRTC measurement harness: real pion participants through a vendored open-source SFU on Kubernetes, plus a catalogue of four ways a call dies quietly | join p95 **12.3 ms** in-cluster; one of the four faults reports **no error at all** while the call never starts |
| [ui-test-orchestrator](https://github.com/lasttoss/ui-test-orchestrator) | Browser suite runner: a hand-written DevTools protocol driver, visual assertions that need two numbers, and a flake policy kept in a committed file | a 250 ms wait for a 900 ms endpoint flaked **43.8%** of runs; waiting 8 s flaked **0 of 168** |
| [tech-radar](https://github.com/lasttoss/tech-radar) | A radar for model releases that explains what changed instead of ranking it - with no model provider by design | 6 of 7 frame fields correct in **9.1 s / 62 tokens**, run locally and quoted with the command |

<details><summary>More repositories (7)</summary>

| Repository | What it is | The number that matters |
|---|---|---|
| [ts-nakama-game-demo](https://github.com/lasttoss/ts-nakama-game-demo) | Nakama server plugin in TypeScript: device auth, four RPCs, an authoritative match, storage-backed game state | private-room reuse without ever handing a player somebody else's room |
| [architecture-diagrams](https://github.com/lasttoss/architecture-diagrams) | How the log pipeline and the multi-region game backend fit together: ClickHouse, Airflow, Kafka, CockroachDB, geo routing | kept as mermaid sources so a diagram can be reviewed in a pull request |
| [go-log-api](https://github.com/lasttoss/go-log-api) | Ingest → rollup → metrics for game telemetry: batched writes, SQL rollups for DAU and revenue, backpressure | 503 under backpressure instead of unbounded memory |
| [otel-game-observability](https://github.com/lasttoss/otel-game-observability) | A game backend small enough to read in one sitting, instrumented so that every step of a match is one span | "which match was slow" answered from a trace, on the stack that produced it |
| [decision-model-service](https://github.com/lasttoss/decision-model-service) | A narrow decision service: one log line in, one of three labels out, with a fallback that always answers and an evaluation that decides whether any of it is worth keeping | p50 **0.04 ms**; it commits to a label 41% of the time and is right 94% of those |
| [k8s-game-server-charts](https://github.com/lasttoss/k8s-game-server-charts) | A Helm chart for a game server: a rollout that does not disconnect the matches in progress, and probes that tell a database blip apart from a dead pod | verified on a kind cluster - 2 pods `1/1 Running`, `helm test` Succeeded, HPA and PDB created |
| [agent-memory-workflow](https://github.com/lasttoss/agent-memory-workflow) | How I run a multi-session agent memory: the rules a session starts with, the handoff it leaves for the next one, and the redactor that keeps a credential out of memory | the redactor is the package with the tests: a token that reaches memory has already leaked, so it is caught before it is written |

</details>

## How I work

- **Measure, then claim.** If a repository says "30 Hz" or "1000 clients", there is a harness in it
  that produced the number, and the run is in the README - `go-loadtest-swarm` is that harness, and its
  own README shows the run where a local server answered in 2ms at the median and 1.2 seconds at worst.
- **The interesting bug is the one that looks like it works.** Five of the fixes in the
  repositories above came from a test or a load run that disagreed with a green checkmark: a spawn
  ring with a sign error putting half the room on the same spot, a catch-all route answering 200
  for every typo, a chat room writing to a nil map, a token validator turning a garbage token into
  a 500, and a fake clock that read its own instant without the lock while handing a tick over -
  found by `-race` the moment the test suite grew, which is the one bug a test kit must not have.
- **One command to run it.** Every repository here starts with `docker compose up` or `make run`,
  and its README says how long the numbers took to produce.
- **Kubernetes is not magic, UDP is not TCP.** The relay ships with the reasoning behind its chart,
  including the rollout deadlock that `hostPort` and `maxUnavailable: 0` cause on a single node.

## Contact

- Email: **3w.rain@gmail.com**
- CV: available on request (EN / VI)
- Open to full-time roles in Hanoi (backend, platform, AI infrastructure) and to remote contracts.

<sub>Everything here is original work written on personal time; see each repository's
`PROVENANCE.md`.</sub>

## Repository standard

Six items, applied where they mean something rather than everywhere. The exclusions are the point of
the table: an item that cannot be honest in a repository of this kind is left out and said so.

| Item | Here |
|---|---|
| `docker-compose.yml` | not applicable - a profile README has no service |
| `Dockerfile` | not applicable - same reason |
| Helm chart | not applicable - same reason |
| Diagram | not applicable - a README-only repository carries no diagrams |
| Tests, run in CI | not applicable - there is no code to test |
| CI + `Makefile` | not applicable - nothing to build |
