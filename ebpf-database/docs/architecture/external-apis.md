# External APIs

Based on the PRD requirements and component design, this project requires minimal external API integrations since it's designed as a standalone per-node system. However, there are specific integrations needed for observability and SIEM platforms.

## External API Integrations

**1. OTLP (OpenTelemetry Protocol) API**
**Purpose:** Export security alerts and system metrics to observability platforms

**Documentation:** [OpenTelemetry Protocol Specification](https://github.com/open-telemetry/opentelemetry-specification/blob/main/specification/protocol/otlp.md)
**Base URL(s):** Configurable endpoints (e.g., `http://localhost:4317`, `https://otel-collector.company.com`)
**Authentication:** HTTP Basic Auth, Bearer Token, or mTLS (configurable)
**Rate Limits:** Configurable rate limiting to prevent overwhelming downstream systems

**Key Endpoints Used:**
- `POST /v1/traces` - Export trace data (for event correlation chains)
- `POST /v1/metrics` - Export system metrics (event processing rates, rule performance)
- `POST /v1/logs` - Export security alerts and system logs

**Integration Notes:** 
- Uses Protocol Buffers for efficient binary serialization
- Supports both HTTP/gRPC transport protocols
- Implements retry logic with exponential backoff
- Configurable batch size and export intervals

**2. SIEM Platform APIs (Optional)**
**Purpose:** Direct integration with existing security information and event management systems

**Documentation:** Varies by platform (Splunk, QRadar, ELK Stack, etc.)
**Base URL(s):** Platform-specific endpoints
**Authentication:** Platform-specific authentication methods
**Rate Limits:** Platform-specific rate limiting policies

**Key Endpoints Used:**
- `POST /api/events` - Send security events (platform-specific format)
- `POST /api/alerts` - Send security alerts
- `GET /api/status` - Check platform connectivity

**Integration Notes:**
- Platform-specific data format conversion required
- Authentication credentials stored securely in configuration
- Failover handling for platform unavailability
- Configurable retry and backoff strategies

**3. Container Runtime APIs (Optional)**
**Purpose:** Enhanced container context for container-aware security monitoring

**Documentation:** [Docker Engine API](https://docs.docker.com/engine/api/), [containerd API](https://github.com/containerd/containerd/blob/main/api/README.md)
**Base URL(s):** Unix socket (`/var/run/docker.sock`) or TCP endpoints
**Authentication:** Unix socket permissions or TLS certificates
**Rate Limits:** Minimal - used only for container metadata lookup

**Key Endpoints Used:**
- `GET /containers/{id}/json` - Get container metadata and configuration
- `GET /containers/{id}/logs` - Get container logs (for correlation)
- `GET /info` - Get runtime information

**Integration Notes:**
- Unix socket access requires appropriate permissions
- Minimal API usage to avoid performance impact
- Container metadata cached to reduce API calls
- Graceful degradation if container runtime unavailable

## No External APIs Required

**Core Functionality:** The system operates completely standalone without external dependencies for:
- eBPF event capture and processing
- Rule evaluation and correlation analysis
- Local alert generation and storage
- Process lifecycle tracking and cleanup

**Integration Philosophy:** External APIs are optional enhancements that don't affect core security monitoring capabilities. The system provides immediate value through local detection and can optionally export data to existing infrastructure.
