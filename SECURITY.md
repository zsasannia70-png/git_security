# Security Audit: Sensitive Data Management

This document outlines the security practices and findings regarding sensitive data management in Git repositories.

## Sensitive Information Never to be Pushed

The following information must **never** be committed or pushed to any Git repository:

- **API Keys:** Access keys for services like AWS, Google Cloud, Twilio, or Stripe.
- **Private Keys:** SSH private keys, PGP keys, or SSL/TLS private certificates.
- **Database Credentials:** Connection strings, usernames, and passwords for databases.
- **Environment Variables:** Configuration files like `.env` that contain secrets.
- **Personal Information:** Passwords, tokens, or any personally identifiable information (PII).
- **Session Tokens:** Authentication tokens or cookies that could grant access to user sessions.

## Research Findings

### Common Vulnerabilities and Risks
Hardcoding secrets in Git repositories is a leading cause of data breaches. Once a secret is committed, it becomes part of the repository's history, making it accessible even if the code is later "cleaned."

- **Automated Exploitation:** Public repositories are constantly monitored by bots (e.g., "GitHub Dorks") that can detect and exploit leaked credentials within seconds.
- **Lateral Movement:** In private repositories, leaked secrets allow attackers who gain initial access to escalate privileges and move laterally across an organization's infrastructure.
- **Credential Sprawl:** Every person or service with access to the repository can view historical secrets, increasing the attack surface.
- **Accidental Public Exposure:** Private repositories can be accidentally made public, instantly exposing all historical secrets to the world.

### Public vs. Private Repositories
- **Public Repositories:** Open to the entire internet. Indexed by search engines and scanned by automated threat actors. Any secret committed is immediately considered compromised.
- **Private Repositories:** Restricted to specific users or teams. While safer from broad internet scanning, they often suffer from a "false sense of security," leading to more hardcoded internal secrets. They are still vulnerable to insider threats and account compromises.

### The Persistence of Git History
Deleting a secret from the current version of a file does **not** remove it from the repository. Git stores the entire history of changes. To truly remove a secret, the entire Git history must be rewritten using tools like `git filter-repo` or BFG Repo-Cleaner, and the secret must be immediately rotated (changed).
