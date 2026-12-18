# Security Policy

## Supported Versions
| Version | Supported |
|---------|-----------|
| Latest  | ✅        |

## Reporting a Vulnerability
**Do not report security vulnerabilities through public GitHub issues.**

Report them privately by emailing: **security@artorias.dev**

Or use GitHub's [Private Vulnerability Reporting](https://github.com/ARtorias742/$(basename $(pwd))/security/advisories/new).

## Security Measures
- Automated vulnerability scanning in CI
- Dependency scanning (Dependabot + govulncheck/pip-audit/npm audit)
- Secret scanning (Gitleaks) in CI and pre-commit
- SBOM generation (CycloneDX)

## Contact
- Email: security@artorias.dev
