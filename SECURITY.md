# Security Guidelines

To ensure the security of this project, the following information must **never** be pushed to the repository:

- **API Keys**: Keys for external services (e.g., OpenAI, AWS, Google Cloud).
- **Private Keys**: SSH keys, SSL certificates, or any cryptographic private keys.
- **Database Credentials**: Usernames, passwords, and connection strings for databases.
- **Environment Variables**: Sensitive configuration stored in `.env` files.
- **Personal Information**: Any data that could identify individuals.
- **Passwords**: Any plaintext or hashed passwords.

## Best Practices

- Use environment variables for sensitive configuration.
- Use a `.gitignore` file to exclude sensitive files from version control.
- Regularly rotate your secrets and keys.
- If you accidentally push sensitive data, revoke the secrets immediately and remove the history from Git.

## Common Vulnerabilities & Risks

- **Permanent Exposure**: Secrets remain in the Git history (`.git` directory) even after being removed from the current codebase. Automated tools like `TruffleHog` or `Gitleaks` scan entire histories to find these.
- **Lateral Movement**: A single leaked API key or SSH key can allow an attacker to move from a code repository to cloud infrastructure (AWS/Azure), databases, or third-party services.
- **Automated Exploitation**: Bots monitor public feeds to scrape secrets in real-time. Cloud credentials are often exploited for crypto-mining within minutes of a push.
- **Supply Chain Compromise**: Leaked CI/CD tokens or package registry keys allow attackers to inject malicious code into production builds.

## Public vs. Private Repositories

| Feature | Public Repositories | Private Repositories |
| :--- | :--- | :--- |
| **Visibility** | Visible to anyone on the internet and indexed by search engines. | Restricted to specific users or teams with granted access. |
| **Primary Threat** | External bots and malicious actors scanning globally. | Insider threats, compromised developer accounts, and lateral movement. |
| **Speed of Breach** | Near-instantaneous (seconds to minutes). | Delayed; usually discovered after a breach or during an internal audit. |
| **Risk Perception** | High; developers are generally more cautious. | Often falsely perceived as "safe," leading to hardcoded credentials. |

**Key Takeaway**: A private repository should be treated with the same security rigor as a public one. A "private" status is only a single configuration change or account compromise away from being exposed.

## Environment Variables Best Practices

To keep secrets out of Git while maintaining a productive development environment:

1.  **Use `.env` files for local development**: Store sensitive configuration (API keys, database URLs) in a `.env` file that stays on your local machine.
2.  **Add `.env` to `.gitignore`**: Ensure your `.gitignore` file explicitly lists `.env` and its variants (e.g., `.env.local`) so they are never accidentally staged or committed.
3.  **Provide a template (`.env.example`)**: Create a template file named `.env.example` that includes only the variable *names* (e.g., `API_KEY=your_key_here`). This allows other developers to know what variables they need to set without exposing actual secrets.
4.  **Use Secret Management in CI/CD**: For production or testing environments, use the built-in secret management tools of your CI/CD provider (e.g., GitHub Actions Secrets, Vercel Environment Variables).
5.  **Audit your code**: Occasionally search your codebase for hardcoded secrets or strings that look like keys.
