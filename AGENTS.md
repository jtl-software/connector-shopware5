## Security baseline (JTL Pragmatic Security Cheat Sheet)

Applies to every AI-assisted change in this repository.

### Code generation

- Validate all inputs.
- Prevent common OWASP vulnerabilities (Injection, XSS).
- Never hardcode secrets.
- Add a brief comment explaining the security decisions made.

### Features and ticket refinement

- When starting a new feature, run an "evil brainstorming" first: act like a malicious hacker, name the 3 easiest practical exploits, and derive 3 acceptance criteria for the ticket.
- Every ticket for a feature touching Auth, Payments or APIs carries at least one security requirement.

### Review before the human PR review

Review the diff for: (1) missing authentication or authorization checks, (2) SQL/NoSQL injection or Cross-Site Scripting, (3) hardcoded passwords, API keys or tokens, (4) missing input validation. Fix every finding.

### Definition of Done

- Secrets: no API key or password committed; secret scanning is green.
- AI security review of the diff (see above) has been run.
- All user input (frontend, client, API payload) is validated.
- A new internet-facing API is reported to the Security Team.
