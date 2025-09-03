# Requirements

## Functional Requirements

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

## Non-Functional Requirements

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
