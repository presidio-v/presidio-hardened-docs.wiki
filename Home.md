# Presidio Security Hardened Toolkits

Welcome to the **Presidio-v** collection of hardened, security-focused wrappers and extensions for popular libraries and platforms.
These projects provide drop-in or component-based security enhancements — enforcing best practices like strict TLS, secret redaction, rate limiting, secure defaults, and OWASP mitigations — while keeping existing code mostly unchanged.

## Core Hardened Libraries

Drop-in hardened replacements and extensions for widely used Python frameworks.

- **[presidio-hardened-requests](https://github.com/presidio-v/presidio-hardened-requests)**
  Security-hardened drop-in replacement for Python `requests` (strict TLS, secret redaction, rate limiting, CVE checks).

- **[presidio-hardened-fastapi](https://github.com/presidio-v/presidio-hardened-fastapi)**
  Hardened layer for FastAPI APIs (strict CORS, per-route rate limiting, request redaction, security headers).

- **[presidio-hardened-flask](https://github.com/presidio-v/presidio-hardened-flask)**
  Hardened enhancements for Flask apps (security headers, rate limiting, secret redaction, hardened sessions/CSRF).

## Specialized & Domain Hardening

Security extensions for specific protocols, platforms, and application domains.

- **[presidio-hardened-opcua](https://github.com/presidio-v/presidio-hardened-opcua)**
  Secure wrapper for OPC UA (python-opcua) in industrial IoT and smart manufacturing (enforced encryption, mutual auth, anomaly detection).

- **[presidio-hardened-esp32](https://github.com/presidio-v/presidio-hardened-esp32)**
  ESP-IDF component for ESP32 embedded IoT (hardened mbedTLS, secure NVS, flash / secure boot helpers, runtime anomaly logging).

- **[presidio-hardened-arch-translucency](https://github.com/presidio-v/presidio-hardened-arch-translucency)**
  Architectural translucency for replication decisions in Docker and Kubernetes deployments.

- **[presidio-hardened-x402](https://github.com/presidio-v/presidio-hardened-x402)**
  Security middleware for x402 agentic payments — PII redaction, spending policy, and replay detection before blockchain commit.

- **[presidio-hardened-vol-assign](https://github.com/presidio-v/presidio-hardened-vol-assign)**
  Multi-objective volunteer assignment for post-disaster ED staffing — FIS + NSGA-II + NRGA (Rabiei et al., ESWA 2023).

- **[presidio-hardened-angellist](https://github.com/presidio-v/presidio-hardened-angellist)**
  Security-hardened Python toolkit for the AngelList Startup/Funding Data API.

## Educational & Research Projects

Coursework and research experiments for the Presidio educational program. Not intended as production drop-ins.

- **[presidio-hardened-crypto-channel](https://github.com/presidio-v/presidio-hardened-crypto-channel)**
  Experiment: authenticated cryptographic channels (key exchange, symmetric encryption, HMAC integrity).

- **[presidio-hardened-vuln-scanner](https://github.com/presidio-v/presidio-hardened-vuln-scanner)**
  Experiment: static and dynamic vulnerability scanning of vulnerable vs. hardened Flask applications.

- **[presidio-hardened-ids](https://github.com/presidio-v/presidio-hardened-ids)**
  Experiment: ML-based intrusion detection with adversarial evasion and retraining.

- **[presidio-hardened-fl](https://github.com/presidio-v/presidio-hardened-fl)**
  Experiment: privacy-preserving federated learning with differential privacy.

## Project Standards

All projects are MIT-licensed, include CodeQL, Dependabot, and secret scanning from day one, and aim to demonstrate proactive security engineering in common ecosystems.

## Goals & Philosophy

- Upstream-first where possible, but original wrappers for full control over defaults.
- Focus on real-world usability: minimal code changes for adopters.
- Continuous hardening against OWASP Top 10, CVEs, and emerging IoT/IIoT threats.

Contributions, issues, and security reports welcome! See individual repo `SECURITY.md` for reporting.

Weekly development progress: **[Dev Updates](Dev-Updates)**.

Last updated: April 2026
