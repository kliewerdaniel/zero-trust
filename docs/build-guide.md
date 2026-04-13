# Zero-Trust AI Coding Agent Build Guide

## Overview
This document provides instructions for building the Zero-Trust AI Coding Agent as specified in prompt.md. The agent is designed to prevent supply chain poisoning, DLL sideloading, and trust inheritance exploits in AI-generated code through a multi-layered security architecture.

## Architecture Components

### 1. Planner Agent (The "Brain")
Responsible for deciding what to do, selecting tools, and generating code snippets.

#### Implementation Details:
- Uses a Static Tool Registry with hardcoded, immutable list of allowed tool endpoints
- Implements Intent Sanitization to strip dynamic variables from prompts
- Queries a Trust Oracle service to confirm endpoint reputation before tool selection

#### Technologies:
- LangChain / LlamaIndex for orchestration
- Custom Static Tool Registry implementation
- Trust Oracle service integration

### 2. Verification Gate (The "Antiviral" Layer)
The checkpoint between Generation and Execution where threats are detected and blocked.

#### Implementation Details:
- Cryptographic Integrity Check: Verifies SHA-256 hashes of downloaded dependencies
- Static Analysis Sandbox: Uses tools like Semgrep or CodeQL to analyze generated code
- Obfuscation Detector: Scans for high entropy strings and hidden payloads

#### Technologies:
- Cryptographic hash libraries (SHA-256)
- Static analysis tools (Semgrep, CodeQL)
- Entropy analysis libraries

### 3. Executor Agent (The "Hands")
Actually runs the code or executes commands in a secure, isolated environment.

#### Implementation Details:
- Ephemeral Containerization: Uses disposable containers for each execution
- Capability-Based Permissions: JSON manifest of specific capabilities per task
- Runtime Telemetry: Monitors container behavior during execution

#### Technologies:
- Container runtime (Docker/Firecracker)
- Capability-based security systems
- Runtime monitoring tools

### 4. Memory Layer (The "Context" Store)
Stores history, learned patterns, and previous successful tasks with security protections.

#### Implementation Details:
- Append-Only & Versioned storage with audit trails
- Trust Scoring system (0-100) for memory entries
- Revalidation mechanism for cached dependencies

#### Technologies:
- PostgreSQL (JSONB) for versioned, auditable storage
- Custom trust scoring algorithms
- Audit logging systems

## Implementation Cheat Sheet

Based on the specification, here's the recommended technology stack:

| Component | Technology | Purpose |
|-----------|------------|---------|
| **Planner** | LangChain / LlamaIndex | Standard orchestration |
| **Trust Oracle** | Redis + Custom Scraper | Fast lookup of domain reputations/hashes |
| **Sandbox** | Firecracker MicroVMs | Faster, lighter isolation than Docker |
| **Static Analyzer** | Semgrep + Custom Rules | Catches "DLL Sideloading" logic |
| **Executor** | gRPC + Container Runtime | Strict permission passing |
| **Memory** | PostgreSQL (JSONB) | Versioned, auditable, append-only storage |

## Build Instructions

### Prerequisites
- Python 3.8+
- Docker or Firecracker runtime
- PostgreSQL database
- Redis cache
- Semgrep static analysis tool
- Git for version control

### Setup Steps

1. **Clone the Repository**
   ```bash
   git clone <repository-url>
   cd heist01
   ```

2. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure Services**
   - Set up PostgreSQL database for memory layer
   - Configure Redis for Trust Oracle
   - Set up Docker/Firecracker for containerization
   - Install and configure Semgrep for static analysis

4. **Environment Configuration**
   Create a `.env` file with:
   ```
   DATABASE_URL=postgresql://user:password@localhost:5432/agent_memory
   REDIS_URL=redis://localhost:6379
   TRUST_ORACLE_UPDATE_INTERVAL=3600
   SANDBOX_NETWORK_POLICY=default-deny
   ```

5. **Run Tests**
   ```bash
   pytest tests/
   ```

6. **Start the Application**
   ```bash
   python -m agent.main
   ```

## Security Considerations

### Verification Gate Implementation
The Verification Gate is critical for stopping attacks like the CPUID watering hole attack:
1. Always verify cryptographic hashes before executing any downloaded code
2. Run static analysis on all generated code before execution
3. Monitor for obfuscation techniques in generated scripts
4. Block execution if any verification step fails

### Container Security
1. Use minimal base images for containers
2. Drop all unnecessary Linux capabilities
3. Run containers as non-root users
4. Implement read-only root filesystems
5. Limit network access to explicitly whitelisted endpoints

### Memory Protection
1. Implement append-only storage to prevent tampering
2. Maintain audit trails for all memory changes
3. Regularly revalidate trusted dependencies
4. Implement trust scoring to detect compromised entries

## Testing Strategy

### Unit Tests
- Test each component in isolation
- Mock external dependencies (Trust Oracle, container runtime)
- Verify security functions (hash checking, capability enforcement)

### Integration Tests
- Test workflows between components
- Verify the complete execution flow
- Test failure scenarios (hash mismatches, malicious code detection)

### Security Tests
- Penetration testing of the verification gate
- Fuzz testing of input validation
- Trust Oracle manipulation attempts
- Container escape attempt simulations

## Deployment

### Development
```bash
docker-compose -f docker-compose.dev.yml up
```

### Production
```bash
docker-compose -f docker-compose.prod.yml up -d
```

### Kubernetes
Helm charts are available in the `k8s/` directory for production deployments.

## Monitoring and Observability

### Metrics to Monitor
- Verification gate pass/fail rates
- Container execution success/failure
- Trust Oracle query latency
- Memory layer performance
- Security event triggers

### Logging
- All security decisions logged with timestamps
- Audit trail for memory modifications
- Execution sandbox logs
- Trust Oracle lookup results

## Troubleshooting

### Common Issues
1. **Hash Mismatch Failures**
   - Verify Trust Oracle is providing correct hashes
   - Check network connectivity to official sources
   - Ensure no man-in-the-middle attacks

2. **Container Startup Failures**
   - Verify Docker/Firecracker installation
   - Check resource limits (memory, CPU)
   - Confirm image availability

3. **Static Analysis False Positives**
   - Review Semgrep rule configurations
   - Adjust sensitivity levels as needed
   - Add exceptions for legitimate patterns

## Maintenance

### Regular Tasks
1. Update Trust Oracle reputation feeds daily
2. Rotate cryptographic keys quarterly
3. Update base container images monthly
4. Review and update Semgrep rules as new threats emerge
5. Audit access logs for suspicious patterns

### Updates
- Follow semantic versioning for all components
- Maintain backward compatibility where possible
- Document breaking changes in release notes
- Provide migration guides for major versions

## References
- CPUID watering hole attack analysis
- Zero Trust security principles
- Supply chain security best practices
- Container security guidelines
- Static analysis tool documentation

---
*Documentation generated based on prompt.md specification*