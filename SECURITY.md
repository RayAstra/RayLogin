# Security Policy

## Reporting a Vulnerability

Please **do not** disclose security vulnerabilities, bypasses, or exploits in public issues or discussions.

Instead, report vulnerabilities privately through GitHub Security Advisories on this repository:
https://github.com/RayAstra/RayLogin/security/advisories/new

Include:
- Affected RayLogin version and server software/Minecraft version
- Steps to reproduce (without targeting live third-party servers)
- Expected vs. actual behavior

## Supported Versions

| Version | Supported |
| --- | --- |
| `1.1` (Beta) | Yes |
| `1.0.3` and earlier | No — please upgrade to `1.1` |

## Operator Reminders

- Never share `plugins/RayLogin/.secret.key`, `config.yml` database credentials, or SQLite backup files containing account hashes.
- Always back up `plugins/RayLogin/` before upgrading or running `/raylogin purge`.
