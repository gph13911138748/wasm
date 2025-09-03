# Components

## Component Architecture

**Repository Structure:** Monorepo with clear component separation
**Service Architecture:** Single standalone binary with embedded components

## Major Components

**1. eBPF Program Manager**
**Responsibility:** Manages eBPF program lifecycle, loading, validation, and cleanup

**Key Interfaces:**
- `load_programs() -> Result<(), Error>` - Load and attach eBPF programs
- `unload_programs() -> Result<(), Error>` - Cleanup eBPF programs on shutdown
- `validate_programs() -> Result<bool, Error>` - eBPF verifier dry-run validation
- `get_program_status() -> ProgramStatus` - Current program loading status

**Dependencies:** Linux kernel eBPF subsystem, aya-rs framework
**Technology Stack:** aya-rs, Linux kernel APIs, capability checking

**2. Event Capture Engine**
**Responsibility:** Captures kernel events through eBPF programs with zero-copy transfer

**Key Interfaces:**
- `start_capture() -> Result<(), Error>` - Begin event capture from kernel
- `stop_capture() -> Result<(), Error>` - Stop event capture
- `get_capture_stats() -> CaptureStats` - Event capture performance metrics
- `configure_sampling(threshold: u32) -> Result<(), Error>` - Adaptive sampling configuration

**Dependencies:** eBPF Program Manager, Ring Buffer Manager
**Technology Stack:** aya-rs ring buffers, Tokio async runtime, zero-copy data transfer

**3. Ring Buffer Manager**
**Responsibility:** Manages zero-copy ring buffers for kernel-to-userspace event transfer

**Key Interfaces:**
- `create_buffer(event_type: EventType, size: usize) -> Result<RingBuffer, Error>` - Create new ring buffer
- `read_events(buffer: &RingBuffer) -> Result<Vec<RawEvent>, Error>` - Read events from buffer
- `get_buffer_stats() -> BufferStats` - Buffer utilization and performance metrics
- `handle_overflow(buffer: &RingBuffer) -> Result<(), Error>` - Handle buffer overflow scenarios

**Dependencies:** Event Capture Engine, Event Processor
**Technology Stack:** aya-rs ring buffers, memory-mapped I/O, overflow handling

**4. Event Processor**
**Responsibility:** Processes raw eBPF events into structured data with enrichment

**Key Interfaces:**
- `process_event(raw_event: RawEvent) -> Result<Event, Error>` - Convert raw event to structured format
- `enrich_event(event: &mut Event) -> Result<(), Error>` - Add metadata and context
- `filter_event(event: &Event) -> bool` - Apply event filtering rules
- `get_processing_stats() -> ProcessingStats` - Event processing performance metrics

**Dependencies:** Ring Buffer Manager, Process Storage Manager
**Technology Stack:** Tokio async runtime, serde for serialization, process filesystem access

**5. Process Storage Manager**
**Responsibility:** Manages process-centric event storage with bounded memory and cleanup

**Key Interfaces:**
- `add_process(process: Process) -> Result<(), Error>` - Add new process to tracking
- `remove_process(pid: u32) -> Result<(), Error>` - Remove process and cleanup events
- `add_event(pid: u32, event: Event) -> Result<(), Error>` - Add event to process
- `get_process_events(pid: u32) -> Result<Vec<Event>, Error>` - Retrieve events for process
- `cleanup_expired_events() -> Result<usize, Error>` - Remove expired events
- `get_memory_usage() -> MemoryUsage` - Current memory utilization

**Dependencies:** Event Processor, Memory Manager
**Technology Stack:** DashMap for concurrent access, bounded Vec storage, LRU cleanup

**6. Correlation Engine**
**Responsibility:** Performs temporal and process-based correlation analysis

**Key Interfaces:**
- `correlate_events(process_id: u32, rule: &Rule) -> Result<CorrelationResult, Error>` - Correlate events for rule evaluation
- `update_correlation_window(process_id: u32, rule_id: &str, event: &Event) -> Result<(), Error>` - Update correlation context
- `get_correlation_context(process_id: u32, rule_id: &str) -> Option<CorrelationContext>` - Get current correlation state
- `cleanup_expired_correlations() -> Result<usize, Error>` - Remove expired correlation contexts

**Dependencies:** Process Storage Manager, Rule Engine
**Technology Stack:** Sliding window algorithms, temporal correlation, state machine patterns

**7. Rule Engine**
**Responsibility:** Evaluates security rules against correlated events

**Key Interfaces:**
- `load_rules(rules: Vec<Rule>) -> Result<(), Error>` - Load and validate security rules
- `evaluate_rule(rule: &Rule, context: &CorrelationContext) -> Result<RuleResult, Error>` - Evaluate single rule
- `hot_reload_rules() -> Result<(), Error>` - Reload rules without restart
- `get_rule_performance() -> Vec<RuleMetrics>` - Rule evaluation performance metrics
- `validate_rule(rule: &Rule) -> Result<ValidationResult, Error>` - Validate rule syntax and logic

**Dependencies:** Correlation Engine, Alert Manager
**Technology Stack:** YAML parsing, rule DSL evaluation, performance profiling

**8. Alert Manager**
**Responsibility:** Generates, deduplicates, and exports security alerts

**Key Interfaces:**
- `generate_alert(rule_match: RuleMatch) -> Result<Alert, Error>` - Create new security alert
- `deduplicate_alert(alert: &Alert) -> Result<Option<Alert>, Error>` - Check for duplicate alerts
- `export_alert(alert: &Alert, format: ExportFormat) -> Result<(), Error>` - Export alert in various formats
- `get_alert_stats() -> AlertStats` - Alert generation and export statistics
- `rate_limit_alerts(rule_id: &str) -> bool` - Apply rate limiting to prevent alert storms

**Dependencies:** Rule Engine, OTLP Exporter
**Technology Stack:** JSON serialization, Protocol Buffers, OTLP export

**9. Memory Manager**
**Responsibility:** Manages bounded memory usage and cleanup operations

**Key Interfaces:**
- `check_memory_pressure() -> MemoryPressure` - Assess current memory usage
- `trigger_cleanup(pressure: MemoryPressure) -> Result<usize, Error>` - Execute cleanup operations
- `get_memory_limits() -> MemoryLimits` - Current memory configuration
- `update_memory_limits(limits: MemoryLimits) -> Result<(), Error>` - Update memory configuration
- `get_cleanup_stats() -> CleanupStats` - Cleanup operation statistics

**Dependencies:** Process Storage Manager, Correlation Engine
**Technology Stack:** Memory monitoring, LRU algorithms, configurable thresholds

**10. OTLP Exporter**
**Responsibility:** Exports alerts and metrics to observability platforms

**Key Interfaces:**
- `export_metrics(metrics: Metrics) -> Result<(), Error>` - Export system metrics
- `export_alerts(alerts: Vec<Alert>) -> Result<(), Error>` - Export security alerts
- `configure_endpoint(endpoint: String, auth: AuthConfig) -> Result<(), Error>` - Configure export endpoint
- `get_export_stats() -> ExportStats` - Export performance and success metrics

**Dependencies:** Alert Manager, Configuration Manager
**Technology Stack:** OTLP protocol, Protocol Buffers, HTTP/gRPC transport

**11. Configuration Manager**
**Responsibility:** Manages system configuration and rule definitions

**Key Interfaces:**
- `load_config(path: &str) -> Result<Config, Error>` - Load configuration from file
- `validate_config(config: &Config) -> Result<ValidationResult, Error>` - Validate configuration
- `reload_config() -> Result<(), Error>` - Reload configuration without restart
- `get_config() -> &Config` - Get current configuration
- `update_config(updates: ConfigUpdates) -> Result<(), Error>` - Update configuration

**Dependencies:** File system, YAML parser
**Technology Stack:** serde-yaml, configuration validation, hot-reload support

## Component Diagrams

```mermaid
graph TB
    subgraph "eBPF Layer"
        EPM[eBPF Program Manager]
        ECE[Event Capture Engine]
        RBM[Ring Buffer Manager]
    end
    
    subgraph "Event Processing"
        EP[Event Processor]
        PSM[Process Storage Manager]
        MM[Memory Manager]
    end
    
    subgraph "Analysis Engine"
        CE[Correlation Engine]
        RE[Rule Engine]
        AM[Alert Manager]
    end
    
    subgraph "Integration"
        OTLP[OTLP Exporter]
        CM[Configuration Manager]
    end
    
    EPM --> ECE
    ECE --> RBM
    RBM --> EP
    EP --> PSM
    PSM --> CE
    CE --> RE
    RE --> AM
    AM --> OTLP
    
    PSM --> MM
    CE --> MM
    CM --> EPM
    CM --> RE
    CM --> OTLP
    
    style EPM fill:#ff6b6b
    style RE fill:#4ecdc4
    style CE fill:#45b7d1
    style OTLP fill:#96ceb4
```

**Key Design Principles:**
- **Single Responsibility**: Each component has one clear purpose
- **Loose Coupling**: Components communicate through well-defined interfaces
- **High Cohesion**: Related functionality grouped within components
- **Dependency Injection**: Configuration and dependencies injected at runtime
- **Async-First**: All I/O operations use Tokio async runtime
- **Error Handling**: Comprehensive error handling with context propagation
