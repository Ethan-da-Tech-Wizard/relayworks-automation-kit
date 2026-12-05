# Security Policy

## Supported Versions

Security fixes are applied to the latest commit on the `main` branch.

| Version | Supported |
| --- | --- |
| `main` (latest) | Yes |
| Older commits | No |

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Instead, report vulnerabilities privately via GitHub Security Advisories:
- Navigate to the **Security** tab of this repository (`Ethan-da-Tech-Wizard/relayworks-automation-kit`) and select **Report a vulnerability**.

Include:
- A clear description of the vulnerability and its potential impact.
- Minimal reproduction steps or proof-of-concept.
- Any affected files, endpoints, or configuration details.

We will acknowledge reports within 72 hours and work to validate, fix, and coordinate disclosure promptly.

## Security Design Notes

- Relayworks binds to loopback (`127.0.0.1`) by default and is intended for local demonstration and training use.
- Dynamic values rendered into HTML templates are escaped, and dynamic CSS color variables (`--accent`) are strictly validated against `/^#[0-9a-fA-F]{3,8}$/` with a safe fallback.
