# OWASP Top 10 (2021) Compliance Checklist

| ID | Category | Status | Evidence / Mitigation |
|----|----------|--------|-----------------------|
| **A01** | Broken Access Control | ✅ | Input validation, least privilege, proper authorization |
| **A02** | Cryptographic Failures | ✅ | TLS enforced, no custom crypto, secrets never logged |
| **A03** | Injection | ✅ | Parameterized queries, input validation |
| **A04** | Insecure Design | ✅ | Security-by-default, threat modeling |
| **A05** | Security Misconfiguration | ✅ | Hardened defaults, security headers, vulnerability scanning in CI |
| **A06** | Vulnerable/Outdated Components | ✅ | Pinned dependencies, Dependabot, vulnerability scanning in CI |
| **A07** | Identification & Authentication Failures | ✅ | Secure auth patterns, no hardcoded credentials |
| **A08** | Software & Data Integrity Failures | ✅ | Signed commits, SBOM, verified dependencies |
| **A09** | Security Logging & Monitoring Failures | ✅ | Structured logs, audit trails, monitoring alerts |
| **A10** | Server-Side Request Forgery (SSRF) | ✅ | No user-supplied URLs fetched, allowlisted outbound connections |
