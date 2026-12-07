## Security baseline (JTL Pragmatic Security Cheat Sheet)

Applies to every AI-assisted change in this repository.

### Code generation

- Validate all inputs.
- Prevent common OWASP vulnerabilities (Injection, XSS).
- Never hardcode secrets (passwords, API keys, tokens, client secrets, connection strings with credentials, private keys, certificates, signing and encryption keys, webhook secrets) in code, config, tests, fixtures, examples, documentation, CI workflows, Dockerfiles or IaC. Read them from environment variables or a secret store, and never write them to logs, error messages or API responses.
- Add a brief comment explaining the security decisions made.

### Features and ticket refinement

- When starting a new feature, run an "evil brainstorming" first: act like a malicious hacker, name the 3 easiest practical exploits, and derive 3 acceptance criteria for the ticket.
- Every ticket for a feature touching Auth, Payments or APIs carries at least one security requirement.

### Review before the human PR review

Review the diff for: (1) missing authentication or authorization checks, including missing ownership or tenant checks (IDOR), (2) injection (SQL/NoSQL, OS command, path traversal) and Cross-Site Scripting, (3) hardcoded secrets (passwords, API keys, tokens, client secrets, connection strings with credentials, private keys, certificates, signing and encryption keys, webhook secrets) in code, config, tests, fixtures, documentation, CI workflows, Dockerfiles, IaC and committed `.env` files, plus secrets or personal data written to logs, error messages or API responses, (4) missing input validation. Fix every finding.

### Definition of Done

- Secrets: no secret of any kind (passwords, API keys, tokens, private keys, connection strings with credentials) committed, including tests, fixtures, examples and CI config; secrets do not appear in logs; secret scanning is green.
- AI security review of the diff (see above) has been run.
- All user input (frontend, client, API payload) is validated.
- A new internet-facing API is reported to the Security Team.
