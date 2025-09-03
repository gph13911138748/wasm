# Goals and Background Context

## Goals
- Deliver low-latency ingest path with zero-copy perf/ring buffers and adaptive batching; target p95 node→gateway < 250ms and p95 node→query-available < 1s.
- Implement SLO-aware adaptive sampling and backpressure to self-protect while preserving 100% of high-signal security events.
- Provide a streaming association/rules engine with temporal correlation and sliding/tumbling windows; user-authored DSL (YAML/SQL-like) for rules.
- Detect and optionally block reverse shells and container escapes out of the box; ship a default security rules pack.
- Offer one-command onboarding (Helm + operator) achieving time-to-first-signal < 30 minutes; safe capability/KPTI checks and verifier dry-run.
- Align with OpenTelemetry semantic conventions and support OTLP exporter for easy integration.
- Ensure multi-tenant isolation and resilience: quotas, token buckets, credit-based backpressure, and WAL spill for overload survival.
- Prioritize critical signals with hot-path queues; maintain minimal overhead on production nodes.
- Drive adoption with clear defaults, docs, and safe fallbacks when LSM is unavailable (detect-only + orchestrated remediation).

## Background Context
This project delivers a Rust-based (aya) eBPF telemetry and rules engine that correlates Linux kernel-level events in real time to detect and optionally block security anomalies (e.g., reverse shells, container escapes, suspicious privilege escalations). The ingest path emphasizes zero-copy and adaptive batching for consistent tail latency, while a controller tunes sampling using SLO signals to keep the system reliable under load.

The engine models events as keyed streams (pid, cgroup, container, binary) and evaluates user-defined rules over sliding/tumbling windows with temporal joins. Out-of-the-box rules target high-signal behaviors; the system integrates with existing observability stacks via OTLP and exposes opinionated installation via Helm/operator for fast onboarding. Where supported, LSM hooks enable pre-emptive denial; otherwise, detect-only mode triggers orchestrated mitigations.

## Change Log
| Date       | Version | Description                          | Author |
|------------|---------|--------------------------------------|--------|
| 2025-09-02 | 0.1.0   | Initial PRD draft (Goals/Background) | PM     |

---

(Review this section. I will proceed to Requirements after your confirmation.)
