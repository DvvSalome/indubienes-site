# AppSec CI

Pipeline profesional en `.github/workflows/security.yml`:

| Capa | Herramienta | Qué busca | Gate |
|------|-------------|-----------|------|
| Secrets | gitleaks | API keys, tokens, credenciales en git | Falla el job |
| SCA | npm audit | CVEs en dependencias (high+) | Falla el job |
| SCA | Trivy FS | CRITICAL/HIGH en filesystem | Falla el job |
| SCA | OSV-Scanner | Base OSV (Google) | SARIF |
| SAST | Semgrep | JS/TS/React/Next/OWASP | Falla con findings |
| SAST | CodeQL | security-extended | Sube a Security tab |

SARIF → **Security → Code scanning**.

Tras el merge: tria alertas; si Semgrep es ruidoso, usa `.semgrepignore` o ajusta configs — no apagues el pipeline. Activa Dependabot en Settings → Code security.
