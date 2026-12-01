### Backend engineer — small experiments, with the numbers left in

I keep a set of self-contained labs. Each one is a single question about a backend system, answered by
running it, and published with the command that reproduces the number. Nothing here is a product; the
point is the measurement.

- **[oom-evidence-lab](https://github.com/lasttoss/oom-evidence-lab)** — six kinds of Java OOM reproduced in containers. Each death leaves one evidence bundle and a nine-field alert; CI re-runs all six cases in 25 s and fails when the docs stop matching the code.
- **[parquet-bench](https://github.com/lasttoss/parquet-bench)** — 5M and 50M rows into ClickHouse, with CPU and RAM read from cgroup instead of estimated, plus the caveats that make the headline number honest.
- **[go-log-api](https://github.com/lasttoss/go-log-api)** — event ingest with batched multi-row writes, rollups computed in SQL, backpressure instead of unbounded buffering.
- **[udp-realtime-gameserver](https://github.com/lasttoss/udp-realtime-gameserver)** — a 30 Hz authoritative room server in Go, with the packet loss and jitter it tolerates written down.
- **[nakama-global-lab](https://github.com/lasttoss/nakama-global-lab)** — a distributed database under a game backend: what actually fails at migration time, and at which step.

**On agent systems.** A separate line of work covers an LLM gateway (routing, quota, cache, audit), a
graded harness for agent runs, and a decision model scored against a fixed case set. Those repositories
stay private; the method is the same as above — define the question, run it, keep the number, and treat
the verifier as something that can itself be wrong.

**Method.** The model proposes; thresholds, routing and the accept/reject path stay in code; a person
approves; CI fails the build when a boundary is crossed.
