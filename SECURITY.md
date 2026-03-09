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

## Best Practices for Environment Variables

Environment variable files (e.g., `.env`) are used to configure local environments without hardcoding secrets in the application. To keep these safe:

1.  **Always use `.gitignore`:** Ensure `.env` and similar local configuration files are explicitly listed in your `.gitignore` file.
2.  **Provide a template:** Create a `.env.example` file with the keys but **no actual values**. This allows other developers to know which variables they need to set locally.
3.  **Use a Secrets Manager:** For production environments, use services like AWS Secrets Manager, HashiCorp Vault, or GitHub Secrets instead of environment files.
4.  **Rotate Secrets Regularly:** Periodically change your API keys and passwords to limit the impact of a potential leak.
5.  **Scan for Leaks:** Use tools like `git-leaks` or `trufflehog` to scan your repository for any accidentally committed secrets.
6.  **Fail Fast:** Ensure your application fails to start if essential environment variables are missing, preventing silent configuration errors.
