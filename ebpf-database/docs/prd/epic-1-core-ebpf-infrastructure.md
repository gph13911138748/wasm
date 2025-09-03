# Epic 1: Core eBPF Infrastructure

## Epic 1 Goal
Establish the foundational eBPF program loading capabilities, basic kernel event capture, daemon framework, and configuration management. This epic proves the core technical approach works and provides the foundation for all subsequent capabilities.

## Story 1.1: Basic Daemon Framework

**As a** system administrator,  
**I want** to install and run the eBPF security daemon as a standalone binary,  
**so that** I have the foundational service running on my system.

### Acceptance Criteria
1. Daemon starts successfully and runs as a systemd service
2. Daemon accepts SIGTERM and shuts down gracefully within 5 seconds  
3. Daemon logs startup, shutdown, and error events to syslog
4. Daemon validates required system capabilities (CAP_BPF, CAP_SYS_RESOURCE) at startup
5. Daemon provides basic health check endpoint or status mechanism

## Story 1.2: Configuration Management

**As a** system administrator,  
**I want** to configure the daemon using YAML configuration files,  
**so that** I can customize behavior without recompiling the binary.

### Acceptance Criteria
1. Daemon reads configuration from /etc/ebpf-security/config.yaml by default
2. Configuration includes log level, buffer sizes, and basic operational parameters
3. Invalid configuration causes startup failure with clear error messages
4. Configuration changes require daemon restart (no hot-reload in v1)
5. Default configuration file provides sensible defaults for typical installation

## Story 1.3: eBPF Program Loading Infrastructure

**As a** security engineer,  
**I want** the daemon to load eBPF programs into the kernel safely,  
**so that** kernel event capture can begin without compromising system stability.

### Acceptance Criteria
1. Daemon performs eBPF verifier dry-run before loading any programs
2. Failed eBPF program loading results in clean daemon shutdown with error reporting
3. Successfully loaded eBPF programs are automatically cleaned up on daemon shutdown
4. Daemon detects and reports kernel compatibility issues (BTF support, eBPF features)
5. Basic capability checks prevent loading in insufficient privilege environments
6. Loaded eBPF programs attach to kernel tracepoints for basic system call monitoring

## Story 1.4: Basic Event Capture

**As a** security engineer,  
**I want** to capture basic kernel events through eBPF programs,  
**so that** I have raw security-relevant data available for processing.

### Acceptance Criteria
1. eBPF programs capture process execution events (execve syscall)
2. Events include process ID, binary path, command line arguments, and timestamp
3. Ring buffer mechanism transfers events from kernel to userspace with zero-copy
4. Event capture handles high-frequency events without dropping data under normal load
5. Basic rate limiting prevents event flood from overwhelming the daemon
6. Daemon continues operating if event capture encounters non-fatal errors

## Story 1.5: Event Processing Foundation

**As a** security engineer,  
**I want** captured events to be processed and structured in userspace,  
**so that** they're ready for correlation analysis and export.

### Acceptance Criteria
1. Raw eBPF events are deserialized into structured Rust data structures
2. Events are enriched with additional metadata (process name, container ID if available)
3. Processed events are queued in bounded memory buffers with overflow handling
4. Event processing maintains sub-100ms latency from capture to structured format
5. Basic event filtering excludes irrelevant system processes (configurable allowlist)
6. Daemon provides metrics on event processing rates and buffer utilization
