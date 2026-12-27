# Security Policy

## Reporting a Vulnerability

Please do **not** open a public GitHub issue for security vulnerabilities.

- Open a [private security advisory](https://github.com/popnow-ai/scoop-bucket/security/advisories/new) on GitHub, or
- Email **support@popnow.ai** with `Security` in the subject line.

## Manifest Integrity

Every Scoop manifest pins the official `@popnow/cli` npm registry tarball URL and verifies its SHA-256 digest before installation.
