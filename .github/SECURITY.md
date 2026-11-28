# Security Policy

## Supported Versions

Only the latest released version of ModScan receives security fixes. Please make sure you are running the most recent release from the [Releases](https://github.com/Hamza-b93/ModScan/releases) page before reporting an issue.

| Version        | Supported          |
| -------------- | ------------------ |
| Latest release | :white_check_mark: |
| Older releases | :x:                |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

Instead, report them privately using GitHub's private vulnerability reporting:

1. Go to the [Security tab](https://github.com/Hamza-b93/ModScan/security) of this repository.
2. Click **Report a vulnerability**.
3. Fill in the form with as much detail as you can.

Please include:

- A description of the vulnerability and its potential impact
- The affected version, platform (Windows, or Linux package type), and how you ran ModScan (binary, AppImage, Snap, Flatpak, or from source)
- Step-by-step instructions to reproduce the issue, including any proof-of-concept code or preset files
- Any suggested mitigation or fix, if you have one

## What to Expect

- **Acknowledgement:** We aim to acknowledge your report within 7 days.
- **Assessment:** We will confirm whether the issue is valid and its severity, and keep you informed of our progress.
- **Fix and disclosure:** We will work on a fix and coordinate a release with you. Once a fix is available, we will publish a security advisory crediting you, unless you prefer to remain anonymous.

If a report is declined, we will explain why.

## Scope

ModScan is a local tool. In scope are issues such as:

- Unauthorized access to or modification of the local ModScan web server (for example, cross-origin requests or DNS rebinding that bypass the localhost Host/Origin checks)
- Path traversal or deletion of files outside the ARMA 3 Steam Workshop directory
- Command injection or unsafe handling of preset files (`.html` / `.preset2`) or Steam `appworkshop_107410.acf` data
- Vulnerabilities in the packaging or release process that could ship tampered binaries

Out of scope:

- Issues that require an attacker to already have local access to your user account
- Problems in third-party dependencies with no demonstrable impact on ModScan (please report those upstream)
- Denial of service that only affects the user's own running session
- Social engineering or physical attacks

## Safe Harbor

We support good-faith security research. If you follow this policy, we will not pursue legal action against you for your research, and we ask that you avoid privacy violations, data destruction, and disruption of service.
