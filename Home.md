# Welcome to the NAURFFXIV Wiki

Welcome to the **NAURFFXIV** monorepo wiki! This repository powers [naurffxiv.com](https://naurffxiv.com/) and its associated Discord services.

## Quick Start

Get your development environment running with a single command:

```bash
make setup && make install
```

For detailed instructions, see the **[Onboarding & Setup](https://github.com/naurffxiv/naur/wiki/Onboarding-&-Setup)** guide.

## Architecture Overview

This monorepo houses several interconnected services:

- **[naurffxiv](https://github.com/naurffxiv/naur/wiki/naurffxiv)**: Next.js web application with Discord OAuth and raid guides.
- **[moddingway](https://github.com/naurffxiv/naur/wiki/moddingway)**: Python Discord moderation bot.
- **[findingway](https://github.com/naurffxiv/naur/wiki/findingway)**: Go-based Party Finder scraper.
- **[clearingway](https://github.com/naurffxiv/naur/wiki/clearingway)**: Go-based Discord role assignment service.
- **[authingway](https://github.com/naurffxiv/naur/wiki/authingway)**: .NET Authentication service.

## Key Documentation

- **[Onboarding & Setup](https://github.com/naurffxiv/naur/wiki/Onboarding-&-Setup)**: Prerequisites, dependency installation, and `make` commands.
- **[QA & Testing]()**: Verification workflows and testing guidelines.
- **[Contributing Guidelines](https://github.com/naurffxiv/naur/blob/main/CONTRIBUTING.md)**: Code style, PR process, and standards.
- **[Security Policy](https://github.com/naurffxiv/naur/blob/main/SECURITY.md)**: Reporting vulnerabilities.
- **[Code of Conduct](https://github.com/naurffxiv/naur/blob/main/CODE_OF_CONDUCT.md)**: Community standards.
- **[License](https://github.com/naurffxiv/naur/blob/main/LICENSE.txt)**: Repository license.

## Community & Support

- **Discord**: [Join the NAURFFXIV Discord](https://discord.gg/naurffxiv)
- **GitHub**: [naurffxiv/naur](https://github.com/naurffxiv/naur)
- **Security**: Report issues to [naurffxiv@gmail.com](mailto:naurffxiv@gmail.com) or via Discord tickets.