# Security

Do not commit Google OAuth client IDs, client secrets, refresh tokens, or generated credentials. Report vulnerabilities through the canonical local mw-lab task ledger and include a minimal reproduction without secrets.

Integration tests must use environment variables and must not require credentials for ordinary build or unit verification.
