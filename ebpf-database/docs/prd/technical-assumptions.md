# Technical Assumptions

## Repository Structure: Monorepo
Single repository containing eBPF programs and Rust daemon code for streamlined development.

## Service Architecture
**Per-Node Architecture**: Each node runs a standalone binary containing:
- eBPF programs for kernel event capture
- Rust daemon for event processing 
- Local correlation engine for real-time anomaly analysis
- OTLP export interface for downstream integration

No centralized components, no gateway - each node is self-contained for analysis and export.

## Testing Requirements
**Full Testing Pyramid**: Unit tests for Rust components, integration tests for eBPF program loading, end-to-end tests for local correlation engine, and performance benchmarking for latency SLOs.

## Additional Technical Assumptions and Requests

**Core Technology Stack:**
- **Primary Language**: Rust (using aya framework for eBPF integration)  
- **eBPF Framework**: aya-rs for type-safe eBPF program development and loading
- **Async Runtime**: Tokio for event processing and correlation analysis
- **Serialization**: Protocol Buffers for OTLP export (or JSON if simpler)
- **Local Storage**: Minimal - only for rule definitions and temporary correlation state

**Per-Node Architecture:**
- **Deployment**: Standalone binary installation (systemd service, direct execution, or simple container)
- **Correlation Engine**: Embedded within each daemon for local event analysis
- **Rule Engine**: Local DSL evaluation with sliding/tumbling window support
- **Export Interface**: OTLP traits for downstream system integration
- **Configuration**: File-based configuration (YAML/TOML) for rules and system settings

**Performance and Reliability:**
- **Zero-Copy Design**: Direct kernel-to-userspace event processing with ring buffers
- **Local Processing**: All correlation and analysis happens per-node to minimize latency
- **Bounded Memory**: Configurable buffer sizes with overflow handling (drop or spill)
- **Self-Protection**: Local backpressure and sampling to prevent node resource exhaustion

**Security and System Integration:**
- **Minimal Privileges**: Only required capabilities for eBPF program loading
- **Standalone Operation**: No external dependencies for core functionality  
- **Configuration Security**: Secure rule loading and validation
- **Export Security**: Secure OTLP connection handling for downstream systems
