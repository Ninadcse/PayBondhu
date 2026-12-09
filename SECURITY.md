# Security Policy

## Reporting a vulnerability

Do not disclose vulnerabilities publicly or include credentials in an issue. Contact the repository owner through a private channel and provide:
- A concise description and affected component
- Reproduction steps
- Potential impact
- Suggested mitigation, if known

## Security requirements
- Never commit secrets, API keys, signing keys or production credentials.
- Use least-privilege access and separate development, staging and production environments.
- Require multi-factor authentication for privileged accounts where supported.
- Validate and authorise all server-side actions.
- Keep dependencies updated and review security alerts.
- Use encrypted transport and appropriately protected storage.
- Maintain backups and test restoration.
- Log sensitive administrative actions without logging passwords, OTPs, tokens or full payment credentials.

## Responsible disclosure
Please allow the owner reasonable time to investigate and remediate before public disclosure.
