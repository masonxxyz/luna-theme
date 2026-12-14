# Security

A custom frontend has the privileges of the desktop app. Treat a change to the installer, the patch, or the upstream revision as a change to trusted code.

## Report a vulnerability

[Open a private security advisory](https://github.com/masonxxyz/luna-theme/security/advisories/new). Include the Luna revision, desktop version, operating system, impact, and minimal reproduction using sample data. Leave out credentials, private conversations, environment files, and real project details. Keep exploit details out of public issues.

For problems reproducible in the bundled frontend, follow [upstream security guidance](https://github.com/pingdotgg/t3code/security/policy).

## Reduce exposure

- Review the version you install and changes before pulling updates. Only run a checkout you trust.
- Keep development on loopback. Avoid exposing Vite to a network.
- If you suspect a compromised frontend, choose **View → Restore Bundled Frontend**, stop the development process, and review connected environments and credentials from a trusted device.
- Security fixes target the current `main` branch. Check the supported upstream version in the README.
