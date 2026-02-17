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

## Pre-commit & Tooling

We use **[prek](https://github.com/j178/prek)** to manage git hooks, ensuring code quality and consistency across the monorepo.

### Setup

Hooks are automatically installed during `make install`. You can run them manually at any time:

```bash
prek run
```

### Core Protections

- **Global Hygiene**: The root `.pre-commit-config.yaml` enforces trailing whitespace removal, end-of-file fixers, and schema validation for YAML/JSON/TOML.
- **Dependency Sync**: A dedicated check ensures that the top-level `dependencies.yml` stays perfectly synchronized with service manifests like `package.json`, `go.mod`, and `uv.lock`.
- **Service-Specific Hooks**: Services define their own deep checks. For example, **moddingway** uses `uv-lock` and `ruff`, while **naurffxiv** enforces `eslint` and `prettier` standards.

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
