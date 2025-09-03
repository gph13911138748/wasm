# Introduction
This document outlines the overall architecture for the eBPF Streaming Association Rules Engine, guiding backend and shared services. It complements the PRD goals (low-latency ingest, adaptive control, secure detection/blocking) and serves as the blueprint for AI-driven development.

## Starter Template or Existing Project
- Decision: Greenfield Rust + aya; no existing gateway or external DB.
- Scaffold suggestion: Cargo workspace with crates `kernel-ebpf`, `agent` (submodules), and `common`.
- Rationale: High cohesion/low coupling; clear ABI contracts; testable boundaries.
