# Source Tree

Based on the chosen repository structure (monorepo) and service architecture (single standalone binary), I'll create a project folder structure that reflects the component organization and follows Rust best practices.

## Project Folder Structure

```
ebpf-security-monitor/
├── Cargo.toml                    # Root package with workspace configuration
├── README.md                     # Project overview and quick start
├── CHANGELOG.md                  # Version history and changes
├── LICENSE                       # Project license
├── .gitignore                   # Git ignore patterns
├── .cargo/                      # Cargo configuration
│   └── config.toml             # Cargo settings and toolchain
├── .github/                     # GitHub workflows and templates
│   ├── workflows/
│   │   ├── ci.yml              # Continuous integration
│   │   ├── release.yml         # Release automation
│   │   └── security.yml        # Security scanning
│   └── ISSUE_TEMPLATE/
│       └── bug_report.md       # Bug report template
├── docs/                        # Project documentation
│   ├── architecture.md          # This architecture document
│   ├── deployment.md            # Deployment guide
│   ├── configuration.md         # Configuration reference
│   ├── rules/                   # Security rule documentation
│   │   ├── default-rules.md    # Default rule pack documentation
│   │   └── custom-rules.md     # Custom rule creation guide
│   ├── api/                     # API documentation
│   │   ├── internal-api.md     # Internal management API
│   │   └── streaming-api.md    # Event streaming API
│   └── examples/                # Usage examples
│       ├── basic-setup.md      # Basic setup example
│       ├── custom-rules.md     # Custom rule examples
│       └── integration.md      # External system integration
├── src/                         # Main source code
│   ├── main.rs                  # Application entry point
│   ├── lib.rs                   # Library root and public API
│   ├── daemon.rs                # Main daemon implementation
│   ├── config/                  # Configuration management
│   │   ├── mod.rs              # Configuration module
│   │   ├── settings.rs         # Application settings
│   │   ├── validation.rs       # Configuration validation
│   │   └── schema/             # Configuration schemas
│   │       ├── mod.rs          # Schema module
│   │       ├── app_config.rs   # Application configuration schema
│   │       ├── rules.rs        # Security rules schema
│   │       └── memory.rs       # Memory configuration schema
│   ├── ebpf/                    # eBPF program management
│   │   ├── mod.rs              # eBPF module
│   │   ├── program_manager.rs  # eBPF program lifecycle
│   │   ├── programs/           # eBPF program implementations
│   │   │   ├── mod.rs          # Programs module
│   │   │   ├── exec_monitor.rs # Process execution monitoring
│   │   │   ├── network_monitor.rs # Network connection monitoring
│   │   │   ├── file_monitor.rs # File system monitoring
│   │   │   └── common.rs       # Common eBPF utilities
│   │   ├── ring_buffer.rs      # Ring buffer management
│   │   └── validation.rs       # eBPF program validation
│   ├── events/                  # Event processing system
│   │   ├── mod.rs              # Events module
│   │   ├── capture.rs          # Event capture engine
│   │   ├── processor.rs        # Event processor
│   │   ├── storage.rs          # Event storage manager
│   │   ├── types.rs            # Event type definitions
│   │   └── enrichment.rs       # Event enrichment logic
│   ├── processes/               # Process tracking system
│   │   ├── mod.rs              # Processes module
│   │   ├── storage.rs          # Process storage manager
│   │   ├── lifecycle.rs        # Process lifecycle tracking
│   │   ├── trees.rs            # Process tree management
│   │   └── cleanup.rs          # Process cleanup logic
│   ├── correlation/             # Correlation engine
│   │   ├── mod.rs              # Correlation module
│   │   ├── engine.rs           # Main correlation engine
│   │   ├── patterns.rs         # Correlation pattern definitions
│   │   ├── windows.rs          # Temporal window management
│   │   ├── state.rs            # Correlation state management
│   │   └── algorithms/         # Correlation algorithms
│   │       ├── mod.rs          # Algorithms module
│   │       ├── temporal.rs     # Temporal correlation
│   │       ├── process.rs      # Process-based correlation
│   │       └── security.rs     # Security pattern correlation
│   ├── rules/                   # Rule engine system
│   │   ├── mod.rs              # Rules module
│   │   ├── engine.rs           # Main rule engine
│   │   ├── compiler.rs         # Rule condition compiler
│   │   ├── evaluator.rs        # Rule evaluator
│   │   ├── types.rs            # Rule type definitions
│   │   ├── conditions.rs       # Rule condition implementations
│   │   ├── actions.rs          # Rule action implementations
│   │   └── packs/              # Security rule packs
│   │       ├── mod.rs          # Rule packs module
│   │       ├── default.rs      # Default security rules
│   │       ├── reverse_shell.rs # Reverse shell detection
│   │       ├── container_escape.rs # Container escape detection
│   │       └── privilege_escalation.rs # Privilege escalation detection
│   ├── alerts/                  # Alert management system
│   │   ├── mod.rs              # Alerts module
│   │   ├── manager.rs          # Alert manager
│   │   ├── generator.rs        # Alert generator
│   │   ├── deduplicator.rs     # Alert deduplication
│   │   ├── formatter.rs        # Alert formatting
│   │   └── export/             # Alert export system
│   │       ├── mod.rs          # Export module
│   │       ├── otlp.rs         # OTLP export implementation
│   │       ├── json.rs         # JSON export implementation
│   │       └── streaming.rs    # Streaming API implementation
│   ├── memory/                  # Memory management system
│   │   ├── mod.rs              # Memory module
│   │   ├── manager.rs          # Memory manager
│   │   ├── bounds.rs           # Memory bounds configuration
│   │   ├── cleanup.rs          # Memory cleanup policies
│   │   ├── pools.rs            # Memory pools
│   │   └── monitoring.rs       # Memory usage monitoring
│   ├── api/                     # Internal API system
│   │   ├── mod.rs              # API module
│   │   ├── health.rs           # Health check endpoints
│   │   ├── metrics.rs          # Metrics endpoints
│   │   ├── status.rs           # Status endpoints
│   │   ├── rules.rs            # Rule management endpoints
│   │   ├── alerts.rs           # Alert query endpoints
│   │   └── streaming.rs        # Event streaming endpoints
│   ├── metrics/                 # Metrics and monitoring
│   │   ├── mod.rs              # Metrics module
│   │   ├── collector.rs        # Metrics collector
│   │   ├── registry.rs         # Metrics registry
│   │   ├── exporters.rs        # Metrics exporters
│   │   └── types.rs            # Metric type definitions
│   ├── utils/                   # Utility functions and helpers
│   │   ├── mod.rs              # Utils module
│   │   ├── time.rs             # Time utilities
│   │   ├── network.rs          # Network utilities
│   │   ├── filesystem.rs       # File system utilities
│   │   ├── container.rs        # Container detection utilities
│   │   └── crypto.rs           # Cryptographic utilities
│   └── error.rs                 # Error type definitions
├── tests/                       # Integration tests
│   ├── common/                  # Common test utilities
│   │   ├── mod.rs              # Common module
│   │   ├── fixtures.rs         # Test fixtures
│   │   ├── helpers.rs          # Test helper functions
│   │   └── mocks.rs            # Mock implementations
│   ├── integration/             # Integration tests
│   │   ├── mod.rs              # Integration tests module
│   │   ├── ebpf_loading.rs     # eBPF program loading tests
│   │   ├── event_processing.rs # Event processing tests
│   │   ├── correlation.rs      # Correlation engine tests
│   │   ├── rule_evaluation.rs  # Rule engine tests
│   │   └── end_to_end.rs       # End-to-end workflow tests
│   └── performance/             # Performance tests
│       ├── mod.rs              # Performance tests module
│       ├── event_throughput.rs # Event throughput tests
│       ├── memory_usage.rs     # Memory usage tests
│       └── latency_tests.rs    # Latency measurement tests
├── benches/                     # Benchmark tests
│   ├── event_processing.rs     # Event processing benchmarks
│   ├── correlation.rs          # Correlation engine benchmarks
│   ├── rule_evaluation.rs      # Rule evaluation benchmarks
│   └── memory_management.rs    # Memory management benchmarks
├── examples/                    # Example applications
│   ├── basic_monitor.rs        # Basic monitoring example
│   ├── custom_rules.rs         # Custom rule creation example
│   └── integration.rs          # External system integration example
├── scripts/                     # Build and deployment scripts
│   ├── build.sh                # Build script
│   ├── install.sh              # Installation script
│   ├── uninstall.sh            # Uninstallation script
│   ├── setup_dev.sh            # Development environment setup
│   └── generate_docs.sh        # Documentation generation
├── config/                      # Configuration examples
│   ├── default.yaml            # Default configuration
│   ├── production.yaml         # Production configuration example
│   ├── development.yaml        # Development configuration example
│   └── rules/                  # Example rule configurations
│       ├── default-rules.yaml  # Default security rules
│       ├── custom-rules.yaml   # Custom rule examples
│       └── high-security.yaml  # High-security configuration
├── systemd/                     # Systemd service files
│   ├── ebpf-security.service   # Main service file
│   └── ebpf-security.sysconfig # Service configuration
├── packaging/                   # Package configuration
│   ├── debian/                 # Debian package configuration
│   │   ├── control             # Package control file
│   │   ├── postinst            # Post-installation script
│   │   ├── prerm               # Pre-removal script
│   │   └── rules               # Debian build rules
│   ├── rpm/                    # RPM package configuration
│   │   └── ebpf-security.spec  # RPM spec file
│   └── docker/                 # Docker configuration
│       ├── Dockerfile          # Docker image definition
│       └── docker-compose.yml  # Docker Compose configuration
└── tools/                       # Development and maintenance tools
    ├── rule_validator.rs        # Rule validation tool
    ├── performance_analyzer.rs  # Performance analysis tool
    ├── memory_profiler.rs      # Memory profiling tool
    └── event_generator.rs      # Synthetic event generator
```

## Key Organization Principles

**1. High Cohesion:**
- **Component-Based**: Each major component has its own directory
- **Related Functionality**: Related code grouped together
- **Clear Boundaries**: Well-defined interfaces between components

**2. Low Coupling:**
- **Module Separation**: Clear separation between different concerns
- **Interface-Based**: Components communicate through well-defined interfaces
- **Dependency Direction**: Dependencies flow in one direction

**3. Rust Best Practices:**
- **Crate Structure**: Follows Rust crate organization conventions
- **Module Hierarchy**: Clear module hierarchy with `mod.rs` files
- **Public API**: Well-defined public API in `lib.rs`

**4. Extensibility:**
- **Configuration-Driven**: Extensibility through configuration files
- **Rule Packs**: Modular rule pack organization
- **Export Formats**: Pluggable export format implementations

**5. Testing Strategy:**
- **Unit Tests**: Tests alongside source code
- **Integration Tests**: Separate integration test directory
- **Performance Tests**: Dedicated performance testing
- **Benchmarks**: Comprehensive benchmarking suite

**6. Deployment Support:**
- **Systemd Integration**: Ready-to-use systemd service files
- **Package Support**: Debian and RPM package configurations
- **Docker Support**: Container deployment configurations
- **Installation Scripts**: Automated installation and setup

**7. Development Experience:**
- **Examples**: Comprehensive example applications
- **Documentation**: Extensive documentation structure
- **Tools**: Development and maintenance utilities
- **Scripts**: Automated build and deployment scripts

## Component Dependencies

```mermaid
graph TB
    subgraph "Core Components"
        MAIN[main.rs] --> DAEMON[daemon.rs]
        DAEMON --> CONFIG[config/]
        DAEMON --> EBPF[ebpf/]
        DAEMON --> EVENTS[events/]
        DAEMON --> PROCESSES[processes/]
        DAEMON --> CORRELATION[correlation/]
        DAEMON --> RULES[rules/]
        DAEMON --> ALERTS[alerts/]
        DAEMON --> MEMORY[memory/]
        DAEMON --> API[api/]
        DAEMON --> METRICS[metrics/]
    end
    
    subgraph "Supporting Components"
        EVENTS --> PROCESSES
        CORRELATION --> PROCESSES
        CORRELATION --> EVENTS
        RULES --> CORRELATION
        RULES --> EVENTS
        ALERTS --> RULES
        ALERTS --> EVENTS
        API --> ALERTS
        API --> RULES
        API --> EVENTS
        METRICS --> EVENTS
        METRICS --> RULES
        METRICS --> CORRELATION
    end
    
    subgraph "Utilities"
        UTILS[utils/] --> EVENTS
        UTILS --> PROCESSES
        UTILS --> CORRELATION
        UTILS --> RULES
        ERROR[error.rs] --> ALL[All Components]
    end
    
    style MAIN fill:#ff6b6b
    style DAEMON fill:#4ecdc4
    style EBPF fill:#45b7d1
    style CORRELATION fill:#96ceb4
    style RULES fill:#feca57
```

This source tree organization ensures:
- **Maintainability**: Clear separation of concerns and logical grouping
- **Extensibility**: Easy to add new components and functionality
- **Testability**: Comprehensive testing structure at all levels
- **Deployability**: Ready-to-use deployment configurations
- **Developer Experience**: Clear structure and comprehensive examples
