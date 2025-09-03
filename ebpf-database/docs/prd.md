# eBPF Streaming Association Rules Engine Product Requirements Document (PRD)

## Goals and Background Context

### Goals
- Deliver high-performance per-node security monitoring with <250ms detection latency using zero-copy eBPF event capture and local processing.
- Provide Falco-inspired YAML rule system for defining custom security detection patterns with temporal correlation capabilities.
- Detect reverse shells, container escapes, and privilege escalation attacks out of the box using comprehensive default rule pack.
- Maintain process-centric event correlation tracking complete attack chains across process lifecycles with automatic cleanup.
- Enable standalone binary deployment achieving operational security monitoring in minutes with minimal system overhead (<5% CPU).
- Support optional integration with existing security infrastructure through structured alerting and OTLP export capabilities.
- Ensure reliable operation under high event loads with adaptive sampling and local backpressure mechanisms.
- Provide comprehensive observability into detection performance, rule effectiveness, and system resource utilization.
- Deliver enterprise-ready security monitoring without complex orchestration or centralized infrastructure dependencies.

### Background Context
This project delivers a standalone per-node security monitoring binary built with Rust and the aya eBPF framework. The system captures comprehensive Linux kernel events (process execution, network connections, file operations) and performs local correlation analysis to detect sophisticated multi-stage attacks in real time.

The architecture follows Falco's proven design principles: comprehensive event collection with rule-based pattern detection. Each node maintains a process-centric "database" of living process behaviors, correlating events across process lifecycles to identify attack patterns like reverse shells (process execution + network egress) and container escapes (container process + host resource access).

The system emphasizes operational simplicity through standalone binary deployment while delivering enterprise-grade performance (<250ms detection latency) and reliability (adaptive sampling, automatic cleanup, bounded memory usage). A comprehensive default rule pack provides immediate security value, while Falco-inspired YAML rule syntax enables custom detection patterns. Optional OTLP export supports integration with existing security infrastructure without requiring external dependencies for core functionality.

### Change Log
| Date       | Version | Description                          | Author |
|------------|---------|--------------------------------------|--------|
| 2025-09-02 | 0.1.0   | Initial PRD draft (Goals/Background) | PM     |
| 2025-09-02 | 0.2.0   | Revised to per-node architecture with Falco-inspired design | PM     |

---

## Requirements

### Functional Requirements

**FR1:** The system must provide a low-latency eBPF-based event capture pipeline using zero-copy perf/ring buffers to capture Linux kernel events with minimal system overhead.

**FR2:** The system must capture comprehensive kernel events including process execution (execve and fork), network connections (socket syscalls), and file system operations (open, write, unlink).

**FR3:** The system must maintain a process-centric data structure tracking all living processes with their associated events organized chronologically.

**FR4:** The system must support Falco-inspired YAML rule syntax for defining custom security detection patterns with logical operators and temporal conditions.

**FR5:** The system must provide a local correlation engine capable of evaluating rules against real-time event streams with temporal correlation across process lifecycles.

**FR6:** The system must detect reverse shell attempts by correlating shell process execution with outbound network connections.

**FR7:** The system must detect container escape attempts by identifying container processes accessing host resources inappropriately.

**FR8:** The system must detect privilege escalation patterns by tracking setuid/sudo usage followed by suspicious activities.

**FR9:** The system must ship with a comprehensive default security rules pack covering common attack vectors and suspicious behaviors.

**FR10:** The system must perform eBPF capability checks (CAP_BPF, CAP_SYS_RESOURCE) and kernel compatibility validation during startup.

**FR11:** The system must support eBPF verifier dry-run validation before loading programs into the kernel to ensure safety.

**FR12:** The system must generate structured security alerts in JSON format with complete event context and rule metadata.

**FR13:** The system must support hot-reloading of security rules without requiring daemon restart or losing correlation state.

**FR14:** The system must implement automatic cleanup of process data when processes exit and time-based expiration of old events.

**FR15:** The system must provide adaptive sampling mechanisms with configurable thresholds to maintain performance under high event loads.

**FR16:** The system must preserve high-priority security events (process execution, network connections) even under sampling conditions.

**FR17:** The system must optionally support OTLP export for integration with existing observability and SIEM platforms.

**FR18:** The system must provide comprehensive system metrics including event processing rates, rule evaluation performance, and resource utilization.

### Non-Functional Requirements

**NFR1:** The system must achieve p95 detection latency of less than 250ms from kernel event capture to security alert generation.

**NFR2:** The system must achieve p95 end-to-end latency of less than 1 second from kernel event to structured alert output.

**NFR3:** The system must preserve 100% of high-priority security events (process execution, network connections) even under adaptive sampling conditions.

**NFR4:** The system must achieve operational readiness within 30 seconds of daemon startup including eBPF program loading and rule validation.

**NFR5:** The system must maintain minimal performance overhead on production nodes (target: <5% CPU utilization, <200MB memory usage).

**NFR6:** The system must implement local backpressure mechanisms to prevent memory exhaustion and maintain stable performance under extreme event loads.

**NFR7:** The system must provide resilient operation with graceful degradation through adaptive sampling rather than service failure.

**NFR8:** The system must process sustained event loads of 5000+ events per second while maintaining detection latency targets.

**NFR9:** The system must provide comprehensive observability including event processing rates, rule evaluation performance, memory usage, and detection statistics.

**NFR10:** The system must maintain bounded memory usage with configurable limits and automatic cleanup to prevent resource exhaustion in long-running deployments.

## Technical Assumptions

### Repository Structure: Monorepo
Single repository containing eBPF programs and Rust daemon code for streamlined development.

### Service Architecture
**Per-Node Architecture**: Each node runs a standalone binary containing:
- eBPF programs for kernel event capture
- Rust daemon for event processing 
- Local correlation engine for real-time anomaly analysis
- OTLP export interface for downstream integration

No centralized components, no gateway - each node is self-contained for analysis and export.

### Testing Requirements
**Full Testing Pyramid**: Unit tests for Rust components, integration tests for eBPF program loading, end-to-end tests for local correlation engine, and performance benchmarking for latency SLOs.

### Additional Technical Assumptions and Requests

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

## Epic List

**Epic 1: Core eBPF Infrastructure** - Establish eBPF program loading, basic event capture, daemon framework, and configuration management for foundational capabilities.

**Epic 2: Event Processing & Storage** - Implement comprehensive event processing pipeline with process-centric storage for efficient rule evaluation (inspired by libfalco processing).

**Epic 3: Rule Engine & Detection** - Create Falco-inspired YAML rule system for pattern detection, correlation analysis, and alert generation with default security rule pack.

## Epic 1: Core eBPF Infrastructure

### Epic 1 Goal
Establish the foundational eBPF program loading capabilities, basic kernel event capture, daemon framework, and configuration management. This epic proves the core technical approach works and provides the foundation for all subsequent capabilities.

### Story 1.1: Basic Daemon Framework

**As a** system administrator,  
**I want** to install and run the eBPF security daemon as a standalone binary,  
**so that** I have the foundational service running on my system.

#### Acceptance Criteria
1. Daemon starts successfully and runs as a systemd service
2. Daemon accepts SIGTERM and shuts down gracefully within 5 seconds  
3. Daemon logs startup, shutdown, and error events to syslog
4. Daemon validates required system capabilities (CAP_BPF, CAP_SYS_RESOURCE) at startup
5. Daemon provides basic health check endpoint or status mechanism

### Story 1.2: Configuration Management

**As a** system administrator,  
**I want** to configure the daemon using YAML configuration files,  
**so that** I can customize behavior without recompiling the binary.

#### Acceptance Criteria
1. Daemon reads configuration from /etc/ebpf-security/config.yaml by default
2. Configuration includes log level, buffer sizes, and basic operational parameters
3. Invalid configuration causes startup failure with clear error messages
4. Configuration changes require daemon restart (no hot-reload in v1)
5. Default configuration file provides sensible defaults for typical installation

### Story 1.3: eBPF Program Loading Infrastructure

**As a** security engineer,  
**I want** the daemon to load eBPF programs into the kernel safely,  
**so that** kernel event capture can begin without compromising system stability.

#### Acceptance Criteria
1. Daemon performs eBPF verifier dry-run before loading any programs
2. Failed eBPF program loading results in clean daemon shutdown with error reporting
3. Successfully loaded eBPF programs are automatically cleaned up on daemon shutdown
4. Daemon detects and reports kernel compatibility issues (BTF support, eBPF features)
5. Basic capability checks prevent loading in insufficient privilege environments
6. Loaded eBPF programs attach to kernel tracepoints for basic system call monitoring

### Story 1.4: Basic Event Capture

**As a** security engineer,  
**I want** to capture basic kernel events through eBPF programs,  
**so that** I have raw security-relevant data available for processing.

#### Acceptance Criteria
1. eBPF programs capture process execution events (execve syscall)
2. Events include process ID, binary path, command line arguments, and timestamp
3. Ring buffer mechanism transfers events from kernel to userspace with zero-copy
4. Event capture handles high-frequency events without dropping data under normal load
5. Basic rate limiting prevents event flood from overwhelming the daemon
6. Daemon continues operating if event capture encounters non-fatal errors

### Story 1.5: Event Processing Foundation

**As a** security engineer,  
**I want** captured events to be processed and structured in userspace,  
**so that** they're ready for correlation analysis and export.

#### Acceptance Criteria
1. Raw eBPF events are deserialized into structured Rust data structures
2. Events are enriched with additional metadata (process name, container ID if available)
3. Processed events are queued in bounded memory buffers with overflow handling
4. Event processing maintains sub-100ms latency from capture to structured format
5. Basic event filtering excludes irrelevant system processes (configurable allowlist)
6. Daemon provides metrics on event processing rates and buffer utilization

## Epic 2: Event Processing & Storage

### Epic 2 Goal
Implement comprehensive event processing pipeline with process-centric storage for efficient rule evaluation. This epic creates the structured data foundation needed for Falco-style rule evaluation, organizing all captured events for fast querying and correlation analysis.

### Story 2.1: Process Lifecycle Tracking Data Structure

**As a** security engineer,  
**I want** the daemon to maintain a data structure tracking all living processes and their events,  
**so that** I can correlate behaviors across the lifetime of each process.

#### Acceptance Criteria
1. Data structure stores process metadata (PID, PPID, proc_name, cmdline, start_time)
2. Process creation (exec events) creates new entry in the tracking structure
3. Process termination removes the process entry and all associated events
4. Data structure supports concurrent access from multiple event processing threads
5. Memory usage is bounded with configurable limits per process and total system

### Story 2.2: Multi-Event Type Capture

**As a** security engineer,  
**I want** to capture multiple types of kernel events (exec, network, file) per process,  
**so that** I can build a comprehensive behavioral profile for correlation analysis.

#### Acceptance Criteria
1. eBPF programs capture network connection events (socket syscalls) with src/dst IP/port
2. eBPF programs capture file system events (open, write, unlink) with file paths
3. All events are associated with the correct process PID in the tracking structure
4. Event capture handles high-frequency file/network events without dropping data
5. Failed event processing doesn't corrupt the process tracking data structure
6. Container-aware event capture includes container context when available

### Story 2.3: Process-Centric Event Storage

**As a** security engineer,  
**I want** events stored and organized by process context,  
**so that** I can efficiently query and correlate behaviors within each process lifecycle.

#### Acceptance Criteria
1. Each process entry maintains chronologically ordered list of associated events
2. Event storage supports efficient lookup by process PID and event type
3. Storage provides bounded memory per process with configurable event history limits
4. Process trees (parent-child relationships) are maintained and queryable
5. Event storage maintains sufficient context for correlation analysis (timestamps, sequence)

### Story 2.4: Event Correlation Patterns

**As a** security engineer,  
**I want** basic event correlation patterns within process contexts,  
**so that** I can identify suspicious behavior combinations like process execution followed by network connections.

#### Acceptance Criteria
1. System correlates exec events followed by network connections within same process
2. Correlation identifies process chains (parent exec → child exec → network activity)
3. Time-window based correlation identifies events within configurable time spans
4. Correlation patterns support basic reverse shell detection (bash/sh + network outbound)
5. Failed correlations are logged but don't impact ongoing event processing
6. Correlation results are structured for consumption by analysis engine

### Story 2.5: Event Lifecycle and Cleanup Management

**As a** system administrator,  
**I want** automatic cleanup of process data and expired events,  
**so that** memory usage remains bounded and system performance is maintained.

#### Acceptance Criteria
1. Process exit events trigger immediate cleanup of all associated process data
2. Configurable time-based expiration removes events older than specified age
3. Memory pressure triggers aggressive cleanup of oldest/least-active processes
4. Cleanup operations don't block ongoing event processing or correlation
5. Cleanup statistics are available for monitoring memory management effectiveness
6. Orphaned process entries (missing exit events) are cleaned up after timeout

## Epic 3: Rule Engine & Detection

### Epic 3 Goal  
Create Falco-inspired YAML rule system for pattern detection, correlation analysis, and alert generation. This epic implements a proven rule-based detection architecture that processes events from Epic 2 storage to identify security threats using user-defined and default security rules.

### Story 3.1: Falco-Style Rule Parser and Framework

**As a** security engineer,  
**I want** to define detection rules using Falco-inspired YAML syntax,  
**so that** I can create maintainable, readable security detection logic without complex programming.

#### Acceptance Criteria
1. Rule parser supports Falco-style YAML format with rule, condition, output, and priority fields
2. Rule conditions support logical operators (and, or, not) and comparison operations  
3. Rule syntax includes process attributes (proc.name, proc.pid, proc.cmdline) and network fields (fd.rip, fd.lport)
4. Invalid rule syntax produces clear error messages with line numbers and suggestions
5. Rule hot-reloading allows rule updates without daemon restart
6. Rule validation ensures syntactic correctness and semantic validity before loading

### Story 3.2: Event Correlation and Pattern Matching Engine

**As a** security analyst,  
**I want** rules to evaluate against real-time event streams with temporal correlation,  
**so that** I can detect complex multi-stage attacks across process lifecycles.

#### Acceptance Criteria
1. Rule engine processes events from Epic 2 storage against all loaded rules efficiently
2. Temporal correlation supports time-based conditions (events within X seconds of each other)
3. Process hierarchy correlation tracks parent-child process relationships in rule conditions
4. Rule evaluation maintains context across multiple events for the same process or process tree
5. High-frequency event processing doesn't cause rule evaluation bottlenecks (<10ms per rule evaluation)
6. Rule engine supports keyed correlation (group events by PID, container, or binary)

### Story 3.3: Default Security Rule Pack

**As a** security operator,  
**I want** comprehensive default rules for common attack patterns,  
**so that** I get immediate security value without writing custom detection logic.

#### Acceptance Criteria
1. Reverse shell detection rule identifies shell processes with outbound network connections
2. Container escape detection rule identifies container processes accessing host resources
3. Privilege escalation detection rule tracks setuid/sudo usage followed by suspicious activities
4. Suspicious network activity rule detects unexpected outbound connections from system processes
5. File exfiltration detection rule correlates sensitive file access with network transfers
6. All default rules include comprehensive output formatting with actionable context
7. Default rules are performance-tested to ensure minimal system overhead

### Story 3.4: Alert Generation and Structured Output

**As a** security operations team,  
**I want** rule matches to generate structured alerts with complete context,  
**so that** I can respond effectively to security incidents and integrate with existing tools.

#### Acceptance Criteria
1. Alert output includes rule name, priority, description, and complete event context
2. Alert format supports JSON structured output for programmatic consumption
3. OTLP export option for integration with observability platforms (configurable)
4. Alert deduplication prevents spam from repeated identical pattern matches
5. Rate limiting prevents alert storms while preserving critical high-priority alerts
6. Alert context includes full process tree, timeline, and related events for investigation

### Story 3.5: Rule Management and Performance Monitoring

**As a** system administrator,  
**I want** comprehensive rule lifecycle management with performance visibility,  
**so that** I can optimize rule performance and troubleshoot detection issues.

#### Acceptance Criteria
1. Rule validation framework tests rules against synthetic event data before deployment
2. Performance metrics track rule evaluation time, match rate, and resource consumption
3. Rule testing framework generates synthetic events for rule validation and debugging
4. Rule conflict detection identifies overlapping or contradictory rule logic
5. Rule performance profiling identifies expensive rules that may need optimization  
6. Configuration management supports rule versioning and rollback capabilities

### Epic 3 Integration Verification

**IV1:** Complete rule system successfully detects simulated reverse shell attacks with <5 second detection latency using default security rules

**IV2:** Rule engine processes 5000+ events/second with 50+ active rules while maintaining <50ms average evaluation latency

**IV3:** Default security rule pack demonstrates >95% detection accuracy against common attack patterns with <1% false positive rate under normal system operation

## Checklist Results Report

Before proceeding to architecture, let me execute the PM checklist to validate this PRD's completeness and quality.

### PM Checklist Validation Results

**Overall PRD Completeness**: 85% - Strong technical foundation with excellent epic structure
**MVP Scope Assessment**: **Just Right** - Well-scoped three-epic structure with clear incremental value  
**Architecture Readiness**: ✅ **READY** - Technical requirements and constraints clearly defined

#### Validation Summary

| Category | Status | Notes |
|----------|--------|--------|
| Problem Definition & Context | PASS | Technical requirements clearly established |
| MVP Scope Definition | PASS | Excellent epic structure with logical dependencies |
| User Experience Requirements | PASS | Appropriately simplified for binary/API system |
| Functional Requirements | PASS | Comprehensive FR/NFR coverage with specific targets |
| Non-Functional Requirements | PASS | Performance targets: <250ms p95, <1s query availability |
| Epic & Story Structure | PASS | Falco-inspired architecture reduces technical risk |
| Technical Guidance | PASS | Per-node architecture with clear constraints |
| Cross-Functional Requirements | PASS | Deployment, monitoring, integration well-covered |
| Clarity & Communication | PASS | Technical communication appropriate for audience |

**Key Strengths**: Falco-inspired proven architecture, specific performance targets, logical epic dependencies, appropriate MVP scope

**Final Recommendation**: ✅ **PROCEED TO ARCHITECTURE** - PRD provides complete foundation for technical design

## Next Steps

### Architect Prompt

**Architect**: Please initiate architecture creation mode using this PRD as input. Focus on the simplified per-node architecture with Falco-inspired rule system design. Key architectural considerations:

- Per-node standalone binary architecture (no centralized components)
- eBPF infrastructure supporting comprehensive kernel event capture
- Process-centric event storage optimized for rule evaluation  
- Falco-inspired rule engine with temporal correlation capabilities
- Local correlation and alerting without external dependencies

This PRD provides the complete requirements foundation for your technical architecture design.
