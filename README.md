### Backend engineer, 14 years. Python · Go · Java · TypeScript

I build services that hold state, take data from many clients at once, and stay up under load — and I
measure them, so every number below can be re-run from the repository that produced it.

- **[agent-platform](https://github.com/lasttoss/agent-platform)** — LLM gateway in Go: per-role RBAC, token quota, multi-layer cache, audit trail, fail-closed on saturation. **249 tests**; **32 concurrent clients → 6,298 rps, p50 4.2 ms** (Python reference on the same bench: 68 rps).
- **[mt-glossary-lab](https://github.com/lasttoss/mt-glossary-lab)** — EN→VI machine translation on CPU (**~120 ms/sentence**) plus a term table for developer vocabulary, scored on a dev set and a holdout set that was never opened while tuning: **0/22 → 20/22** required terms.
- **[oom-evidence-lab](https://github.com/lasttoss/oom-evidence-lab)** — **6 kinds** of Java OOM reproduced in containers; each death leaves one evidence bundle and a 9-field alert. CI re-runs all 6 cases in **25 s** and fails if the docs stop matching.
- **[parquet-bench](https://github.com/lasttoss/parquet-bench)** — 5M and 50M rows into ClickHouse, with CPU/RAM read from cgroup rather than guessed, and the caveats that make the headline number honest.
- **[go-log-api](https://github.com/lasttoss/go-log-api)** — event ingest and metric rollups in Go: batched multi-row writes, rollups computed in SQL, Prometheus metrics, backpressure instead of unbounded buffering.
- **[pgvector-recall-lab](https://github.com/lasttoss/pgvector-recall-lab)** — recall measured against a fixed question set, not eyeballed.

**How I work:** the model writes proposals; rules, thresholds and the classification path stay in code; a person approves; CI fails the build when the boundary is crossed.
