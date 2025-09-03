# Coding Standards

## Core Standards

**Languages & Runtimes:** Rust 1.89.0, Tokio (Latest)
**Style & Linting:** rustfmt, clippy with strict configuration
**Test Organization:** Tests alongside source code with integration test directory

## Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Functions | snake_case | `process_event()` |
| Variables | snake_case | `event_count` |
| Constants | SCREAMING_SNAKE_CASE | `MAX_EVENTS_PER_PROCESS` |
| Types | PascalCase | `ProcessInfo` |
| Modules | snake_case | `event_processor` |

## Critical Rules

- **Never use `unwrap()` in production code - use proper error handling**
- **All API responses must use structured error types**
- **Database queries must use bounded memory with cleanup**
- **All async operations must have timeout handling**
- **Memory usage must be bounded and monitored**
