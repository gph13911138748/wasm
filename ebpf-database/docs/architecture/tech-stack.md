# Tech Stack

## Technology Stack Table

| Category | Technology | Version | Purpose | Rationale |
|----------|------------|---------|---------|------------|
| **Language** | Rust | 1.89.0 | Primary development language | Zero-cost abstractions, memory safety, excellent eBPF ecosystem support |
| **eBPF Framework** | aya-rs | Latest | eBPF program development | Type-safe eBPF, active development, excellent Rust integration |
| **Async Runtime** | Tokio | Latest | Event processing runtime | High-performance async runtime, excellent for event-driven systems |
| **Serialization** | Protocol Buffers | Latest | Industry standard for observability, efficient binary format |
| **Configuration** | serde-yaml | Latest | YAML configuration parsing | Human-readable configs, excellent Rust integration |
| **Logging** | tracing + tracing-subscriber | Latest | Structured logging | Modern Rust logging, excellent performance and features |
| **Error Handling** | anyhow + thiserror | Latest | Error management | Rust ecosystem standard, excellent error context |
| **Testing** | tokio-test | Latest | Async testing utilities | Tokio ecosystem integration, excellent for testing async code |
| **Benchmarking** | criterion | Latest | Performance benchmarking | Statistical benchmarking, excellent for latency measurements |
| **Memory Management** | dashmap | Latest | Concurrent process storage | Lock-free concurrent maps for high-performance process tracking |
| **Time Handling** | chrono | Latest | Timestamp processing | Comprehensive time utilities for correlation and TTL |
| **Network Utilities** | socket2 | Latest | Low-level socket operations | Direct socket control for network monitoring |
| **Container Detection** | procfs | Latest | Process filesystem access | Container context detection and process information |

**Cloud Infrastructure:** N/A - This is a standalone per-node system with no cloud dependencies

**Key Design Decisions:**
- **All Rust crates use latest stable versions** for maximum features and security updates
- **No external cloud dependencies** - system operates completely standalone
- **Configuration-driven extensibility** instead of runtime plugin system
- **Performance-optimized crates** for high-throughput event processing
- **Comprehensive testing and benchmarking** tools for quality assurance

**Technology Rationale:**
- **Rust 1.89.0**: Latest stable version with performance improvements and security updates
- **aya-rs**: Best-in-class eBPF framework for Rust with excellent type safety
- **Tokio**: Industry-standard async runtime for high-performance event processing
- **Latest crates**: Ensure we get the most recent features, performance improvements, and security updates
