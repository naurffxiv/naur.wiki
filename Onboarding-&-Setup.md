# Onboarding & Setup

This guide will help you set up your development environment and get the NAUR monorepo running locally. It is designed to be accessible even if you are unfamiliar with Docker.

## Overview

- **Goal**: Get a working development environment across all services.
- **Target Audience**: Developers familiar with Git and at least one of our core languages (Node.js, Python, Go, .NET). No deep Docker knowledge is required.

## Prerequisites

Before starting, ensure you have the following installed:

- **Git**
- **Docker Desktop** (Required for databases/services, but you won't need to run complex Docker commands manually. Ensure it is running in the background.)
- **Make** ([Download for Windows](https://gnuwin32.sourceforge.net/packages/make.htm) or run `make check` to validate tool presence; run `make troubleshoot` to check versions)

> [!NOTE]
> On Windows, we use PowerShell Core (`pwsh`) for all scripts. If you don't have `make` installed, you can still run the scripts in `scripts/makefile/*.ps1` directly, though `make` is preferred for consistent commands.

## Quick Start (One-Time)

Run these commands in order from the repository root:

```bash
make setup    # Install system compilers (.NET, Node, Python, Go)
make install  # Parallel install of all service dependencies
make build    # Build and validate all services
```
## Common Commands

For a full list of available commands, run `make help`.

| Command             | Description                                           |
| :------------------ | :---------------------------------------------------- |
| `make help`         | List all available Makefile targets.                  |
| `make build`        | Build and validate all services.                      |
| `make lint`         | Run linters for all services.                         |
| `make format`       | Auto-fix linting and formatting issues.               |
| `make troubleshoot` | Run health checks and diagnose environment issues.    |
| `make aspire-run`   | Launch the full stack using .NET Aspire. (Still not fully implemented)             |
| `make clean`        | Remove build artifacts (node_modules, bin/obj, etc.). |


## Monorepo Layout

The repository is organized into services:

| Service                | Language/Framework   | Primary Purpose                  | Key Features                                                     | Deployment           | Wiki                      |
| :--------------------- | :------------------- | :------------------------------- | :--------------------------------------------------------------- | :------------------- | :------------------------ |
| `services/naurffxiv`   | Node.js (Next.js 15) | Main web application             | MDX-based raid guides, Discord OAuth, role-based access control  | Netlify | [View](/wiki/naurffxiv/)  |
| `services/moddingway`  | Python 3.x           | Discord moderation bot & Databse | Strike/exile/ban systems, PostgreSQL database, automated cleanup | -                    | [View](/wiki/moddingway)  |
| `services/findingway`  | Go 1.2x              | Party Finder scraper             | Scrapes xivpf.com every 3 minutes, posts filtered listings       | -                    | [View](/wiki/findingway)  |
| `services/clearingway` | Go 1.2x              | Discord Role Assigment           | FFLogs integration, role assignment based on parse data          | -                    | [View](/wiki/clearingway) |
| `services/authingway`  | .NET                 | Authentication service           | Centralized auth for the ecosystem                               | -                    | [View](/wiki/authingway)  |

## Troubleshooting

If you encounter issues:

1. Run `make troubleshoot` to get a health report of your environment.
2. Run `make clean` or `make clean-all` to remove build artifacts and start fresh.
3. run `make kill-dev` to force-stop any stuck background development processes.
4. Ensure **Docker Desktop** is running.
5. Restart your terminal after `make setup` to pick up path changes.

## Contributing

Please follow our guidelines in `CONTRIBUTING.md`:

- Self-review your code.
- Test changes locally.
- **If adding a new feature, we encourage you to add unit tests.**
- Link relevant tickets in PR descriptions.
- Adhere to the [Code of Conduct](https://github.com/naurffxiv/naur/blob/main/CODE_OF_CONDUCT.md).

For questions, join our [Discord](https://discord.gg/naurffxiv).

## Additional Resources

-
-
-
