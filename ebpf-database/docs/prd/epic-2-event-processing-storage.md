# Epic 2: Event Processing & Storage

## Epic 2 Goal
Implement comprehensive event processing pipeline with process-centric storage for efficient rule evaluation. This epic creates the structured data foundation needed for Falco-style rule evaluation, organizing all captured events for fast querying and correlation analysis.

## Story 2.1: Process Lifecycle Tracking Data Structure

**As a** security engineer,  
**I want** the daemon to maintain a data structure tracking all living processes and their events,  
**so that** I can correlate behaviors across the lifetime of each process.

### Acceptance Criteria
1. Data structure stores process metadata (PID, PPID, proc_name, cmdline, start_time)
2. Process creation (exec events) creates new entry in the tracking structure
3. Process termination removes the process entry and all associated events
4. Data structure supports concurrent access from multiple event processing threads
5. Memory usage is bounded with configurable limits per process and total system

## Story 2.2: Multi-Event Type Capture

**As a** security engineer,  
**I want** to capture multiple types of kernel events (exec, network, file) per process,  
**so that** I can build a comprehensive behavioral profile for correlation analysis.

### Acceptance Criteria
1. eBPF programs capture network connection events (socket syscalls) with src/dst IP/port
2. eBPF programs capture file system events (open, write, unlink) with file paths
3. All events are associated with the correct process PID in the tracking structure
4. Event capture handles high-frequency file/network events without dropping data
5. Failed event processing doesn't corrupt the process tracking data structure
6. Container-aware event capture includes container context when available

## Story 2.3: Process-Centric Event Storage

**As a** security engineer,  
**I want** events stored and organized by process context,  
**so that** I can efficiently query and correlate behaviors within each process lifecycle.

### Acceptance Criteria
1. Each process entry maintains chronologically ordered list of associated events
2. Event storage supports efficient lookup by process PID and event type
3. Storage provides bounded memory per process with configurable event history limits
4. Process trees (parent-child relationships) are maintained and queryable
5. Event storage maintains sufficient context for correlation analysis (timestamps, sequence)

## Story 2.4: Event Correlation Patterns

**As a** security engineer,  
**I want** basic event correlation patterns within process contexts,  
**so that** I can identify suspicious behavior combinations like process execution followed by network connections.

### Acceptance Criteria
1. System correlates exec events followed by network connections within same process
2. Correlation identifies process chains (parent exec → child exec → network activity)
3. Time-window based correlation identifies events within configurable time spans
4. Correlation patterns support basic reverse shell detection (bash/sh + network outbound)
5. Failed correlations are logged but don't impact ongoing event processing
6. Correlation results are structured for consumption by analysis engine

## Story 2.5: Event Lifecycle and Cleanup Management

**As a** system administrator,  
**I want** automatic cleanup of process data and expired events,  
**so that** memory usage remains bounded and system performance is maintained.

### Acceptance Criteria
1. Process exit events trigger immediate cleanup of all associated process data
2. Configurable time-based expiration removes events older than specified age
3. Memory pressure triggers aggressive cleanup of oldest/least-active processes
4. Cleanup operations don't block ongoing event processing or correlation
5. Cleanup statistics are available for monitoring memory management effectiveness
6. Orphaned process entries (missing exit events) are cleaned up after timeout
