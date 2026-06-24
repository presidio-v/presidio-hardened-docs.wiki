# Presidio Security Hardened Toolkits

Welcome to the **Presidio-v** collection of hardened, security-focused wrappers and extensions for popular libraries and platforms.
These projects provide drop-in or component-based security enhancements — enforcing best practices like strict TLS, secret redaction, rate limiting, secure defaults, and OWASP mitigations — while keeping existing code mostly unchanged.

Categories below mirror the project catalog at [presidio-group.eu/projects](https://www.presidio-group.eu/projects/).

## Flagship Products

- **[presidio-hardened-x402](https://github.com/presidio-v/presidio-hardened-x402)**
  Secure and compliant HTTP payments for AI agents operating under EU rules.

- **[presidio-hardened-arch-translucency](https://github.com/presidio-v/presidio-hardened-arch-translucency)**
  Performance control framework for agentic workloads in the cloud.

- **presidio-hardened-ikigov-assess** *(coming soon — launching mid-2026)*
  Framework for evaluating AI systems against governance requirements.

## Hardened Foundations — Web & API

- **[presidio-hardened-requests](https://github.com/presidio-v/presidio-hardened-requests)**
  Hardened HTTP client for Python. TLS enforced, timeouts required.

- **[presidio-hardened-fastapi](https://github.com/presidio-v/presidio-hardened-fastapi)**
  Hardened middleware stack for FastAPI services.

- **[presidio-hardened-flask](https://github.com/presidio-v/presidio-hardened-flask)**
  Hardened middleware stack for Flask services.

- **[presidio-hardened-angellist](https://github.com/presidio-v/presidio-hardened-angellist)**
  Security-hardened Python toolkit for the AngelList Startup/Funding Data API.

## Industrial & Industry-5.0

- **[presidio-hardened-opcua](https://github.com/presidio-v/presidio-hardened-opcua)**
  Hardened OPC UA client and server, aligned to OPC UA security profiles.

- **[presidio-hardened-esp32](https://github.com/presidio-v/presidio-hardened-esp32)**
  Hardened ESP-IDF primitives for embedded systems.

## Assessment & Transparency

- **[presidio-hardened-vol-assign](https://github.com/presidio-v/presidio-hardened-vol-assign)**
  Volunteer assignment tool for catastrophic scenarios and disaster response.

- **presidio-assessor** *(coming soon — in development)*
  CLI for ISO 17021-1 aligned assessments.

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

Weekly research notes: **[Research Notes](Research-Notes)**.

Last updated: April 2026
