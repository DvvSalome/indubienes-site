# AppSec CI

Pipeline profesional en `.github/workflows/security.yml`.

Este pipeline **bloquea solo hallazgos serios**: high/critical en SCA y Semgrep ERROR/CRITICAL. Los findings informational, low, moderate, style o warning **no tumban el build**.

| Capa | Herramienta | Qué busca | Gate |
|------|-------------|-----------|------|
| Secrets | gitleaks | API keys, tokens, credenciales en git | Falla el job |
| SCA | npm audit | CVEs high/critical en dependencias | Falla el job (`--audit-level=high`; moderate/low no fallan) |
| SCA | Trivy FS | CRITICAL/HIGH en filesystem | Falla el job; low/medium no fallan |
| SCA | OSV-Scanner | Base OSV (Google) | Solo reporte (SARIF, continue-on-error) |
| SAST | Semgrep | JS/TS/React/Next/OWASP | Falla solo con ERROR/CRITICAL |
| SAST | CodeQL | security-extended | Sube a Security tab; el job falla si el análisis no corre |

SARIF → **Security → Code scanning**.

Semgrep usa `p/javascript`, `p/typescript`, `p/react`, `p/nextjs` y `p/owasp-top-ten`. Se omitió `p/security-audit` porque inunda warnings. El CLI actual filtra `--severity ERROR` (equivalente high); el job también trata CRITICAL del registry como bloqueante, porque ese flag no incluye CRITICAL.

Tras el merge: tria alertas high/critical y Semgrep ERROR. Si hace falta silenciar ruido residual, usa `.semgrepignore` — no apagues el pipeline. Activa Dependabot en Settings → Code security.
