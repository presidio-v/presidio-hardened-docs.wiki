# Presidio Security Hardened Toolkits

Welcome to the **Presidio-v** collection of hardened, security-focused wrappers and extensions for popular libraries and platforms.  
These projects provide drop-in or component-based security enhancements — enforcing best practices like strict TLS, secret redaction, rate limiting, secure defaults, and OWASP mitigations — while keeping existing code mostly unchanged.

## Current Hardened Projects

- **[presidio-hardened-requests](https://github.com/presidio-v/presidio-hardened-requests)**  
  Security-hardened drop-in replacement for Python `requests` (strict TLS, secret redaction, rate limiting, CVE checks).

- **[presidio-hardened-fastapi](https://github.com/presidio-v/presidio-hardened-fastapi)**  
  Hardened layer for FastAPI APIs (strict CORS, per-route rate limiting, request redaction, security headers).

- **[presidio-hardened-flask](https://github.com/presidio-v/presidio-hardened-flask)**  
  Hardened enhancements for Flask apps (security headers, rate limiting, secret redaction, hardened sessions/CSRF).

- **[presidio-hardened-opcua](https://github.com/presidio-v/presidio-hardened-opcua)**  
  Secure wrapper for OPC UA (python-opcua) in industrial IoT/smart manufacturing (enforced encryption, mutual auth, anomaly detection).

- **[presidio-hardened-esp32](https://github.com/presidio-v/presidio-hardened-esp32)**  
  ESP-IDF component for ESP32 embedded IoT (hardened mbedTLS, secure NVS, flash/secure boot helpers, runtime anomaly logging).

All projects are MIT-licensed, include CodeQL, Dependabot, and secret scanning from day one, and aim to demonstrate proactive security engineering in common ecosystems.

## Goals & Philosophy
- Upstream-first where possible, but original wrappers for full control over defaults.
- Focus on real-world usability: minimal code changes for adopters.
- Continuous hardening against OWASP Top 10, CVEs, and emerging IoT/IIoT threats.

Contributions, issues, and security reports welcome! See individual repo SECURITY.md for reporting.

Last updated: March 2026
