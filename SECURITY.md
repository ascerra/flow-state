# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in Flow State, please report it responsibly.

**Do not open a public issue for security vulnerabilities.**

Instead, please send an email or open a private security advisory through GitHub:

1. Go to the **Security** tab of this repository
2. Click **Report a vulnerability**
3. Provide a detailed description of the issue

## What We Consider Security Issues

- Skills that could expose API tokens or credentials
- Generated HTML demos that could execute malicious code
- SKILL.md instructions that could lead to unintended data exposure
- Any pattern that could cause the AI to leak sensitive environment variables

## Design for Safety

Flow State skills are designed with security in mind:

- **No credentials in code** — All tokens are read from environment variables
- **Preview before action** — Users see exactly what will happen before it does
- **Confirmation required** — No external API calls without explicit user approval
- **No data storage** — Skills don't persist any data between sessions

## Supported Versions

| Version | Supported |
|---------|-----------|
| Latest  | Yes       |

## Response Timeline

- **Acknowledgment**: Within 48 hours
- **Assessment**: Within 1 week
- **Fix/Disclosure**: Within 30 days
