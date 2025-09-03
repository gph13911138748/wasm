# High Level Architecture

## Technical Summary
- On-node, self-contained pipeline: eBPF (aya) → Agent modules (filter → analysis → store → alert), no central gateway or database.
- In-memory, windowed data structures with TTL; ephemeral by design; optional minimal spill/log for debugging.
- Adaptive batching on perf/ring buffers; local backpressure and SLO-aware sampling inside the agent.
- Pluggable alert sinks (webhook/syslog/stdout); configuration-driven; robust error handling.

## High Level Overview
- Style: Event-driven, single-node agent with internal modules; no external gateway.
- Repository: Monorepo (crates: `kernel-ebpf`, `agent`, `common`).
- Service Architecture: Kernel eBPF + single agent binary; no external data stores; alert dispatch to chosen sink(s).
- Primary Data Flow: Kernel events → filter (drop/accept) → analysis (windows/joins) → store (in-memory state) → alert → (optional) export/log.
- Key Decisions: Zero-copy ingest, local backpressure, in-memory TTL store, modular agent boundaries.

```mermaid
graph TD
  subgraph Node
    A[eBPF Programs (aya)] --> B[Agent.Ingest: Perf/Ring + Adaptive Batch]
    B --> C[Agent.Filter: allow/drop, sampling, class routing]
    C --> D[Agent.Analysis: windows, temporal joins, rules]
    D --> E[Agent.Store: TTL maps, ring buffers, sliding windows]
    D --> F[Agent.Alert: format, route, sinks]
    B --> G[Agent.ErrorHandling: retries, backoff, circuit-breakers]
    H[Agent.Config: rules, sampling, sinks, thresholds] --> C
    H --> D
    H --> F
  end
```

## Architectural and Design Patterns
- Event-driven pipeline inside one process; modules via bounded channels/queues.
- Hexagonal/Clean separation: core rule evaluation independent of eBPF/IO; adapters for IO and sinks.
- Local backpressure: bounded queues + adaptive sampling; no cross-node coordination.
- In-memory state with TTL and sliding windows; deterministic eviction and bounded memory.
- Pluggable alert sink interface (trait): webhook (HTTP), syslog, stdout, file.
- Config-as-data: hot-reloadable rules/policies; feature flags for optional probes.

## Agent Module Boundaries
- `agent/filter`: classify, sample, early-drop; per-signal routing; default security pack toggles.
- `agent/analysis`: rule graph (temporal patterns, thresholds, set membership); window manager.
- `agent/store`: lock-free TTL maps, ring buffers; per-key (pid/cgroup/container/bin) indices.
- `agent/alert`: formatters, rate limits, batching; sinks: webhook/syslog/stdout.
- `agent/error_handling`: retries/backoff, jitter, circuit breakers; dead-letter queue (in-memory).
- `agent/config`: load/validate; live-reload; schema for rules/sampling/sinks/thresholds.
- `kernel-ebpf`: exec/net/ns/mount/cap probes; stable ABI/event envelope.
- `common`: event envelope, map keys, feature flags, metrics types.
