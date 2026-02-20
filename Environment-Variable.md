# Environment Variable Reference

All env vars across every NAUR service, organized by required vs optional.

## naurffxiv (`services/naurffxiv`)

Copy `.env.example` -> `.env.local` before first run.

### Required

| Variable                    | Description                                                                           |
| --------------------------- | ------------------------------------------------------------------------------------- |
| `DISCORD_CLIENT_ID`         | Discord OAuth application client ID                                                   |
| `DISCORD_CLIENT_SECRET`     | Discord OAuth application client secret                                               |
| `BOT_TOKEN`                 | Discord bot token used for guild member role lookups                                  |
| `GUILD_ID`                  | Discord server (guild) ID                                                             |
| `NEXTAUTH_URL`              | Base URL of the app (`http://localhost:3000` in dev, `https://naurffxiv.com` in prod) |
| `NEXTAUTH_SECRET`           | Secret for signing/encrypting JWTs. Generate with: `openssl rand -base64 32`          |
| `NEXT_PUBLIC_ADMIN_ROLE_ID` | Discord role ID for the Admin role                                                    |
| `NEXT_PUBLIC_MOD_ROLE_ID`   | Discord role ID for the Moderator role                                                |
| `NEXT_PUBLIC_DEV_ROLE_ID`   | Discord role ID for the Developer role                                                |
| `NEXT_PUBLIC_EVENT_ROLE_ID` | Discord role ID for the Event Staff role                                              |

> **Note:** `NEXT_PUBLIC_*` role IDs are bundled into client-side JS, they are not secret, but they do expose internal Discord server structure.

> **Note:** Discord OAuth callback URL must be registered in the Discord Developer Portal, e.g. `http://localhost:3000/api/auth/callback/discord`.

### Optional

| Variable                | Default | Description                                                                                                       |
| ----------------------- | ------- | ----------------------------------------------------------------------------------------------------------------- |
| `DISCORD_INFO_WEBHOOK`  | -       | Discord webhook URL for info-level logs                                                                           |
| `DISCORD_WARN_WEBHOOK`  | -       | Discord webhook URL for warning-level logs                                                                        |
| `DISCORD_ERROR_WEBHOOK` | -       | Discord webhook URL for error-level logs                                                                          |
| `DISCORD_DEBUG_WEBHOOK` | -       | Discord webhook URL for debug-level logs                                                                          |
| `DEBUG_NEXT_AUTH_ROUTE` | `false` | Enable verbose NextAuth route logging                                                                             |
| `DEBUG_DISCORD`         | `false` | Enable verbose Discord API call logging                                                                           |
| `DEBUG_WEBHOOK`         | `false` | Enable webhook log shipping (webhooks are no-ops without this)                                                    |
| `GITHUB_TOKEN`          | -       | GitHub personal access token for authenticated API calls in `helpers.js` (avoids rate limits on release fetching) |

---

## moddingway (`services/moddingway`)

Copy `.env_example` -> `.env` before first run.

### Required

| Variable                 | Description                                                       |
| ------------------------ | ----------------------------------------------------------------- |
| `POSTGRES_USER`          | PostgreSQL username                                               |
| `POSTGRES_PASSWORD`      | PostgreSQL password                                               |
| `POSTGRES_HOST`          | PostgreSQL host (e.g., `localhost` or `postgres_local` in Docker) |
| `DISCORD_TOKEN`          | Discord bot token                                                 |
| `GUILD_ID`               | Discord server (guild) ID                                         |
| `MOD_LOGGING_CHANNEL_ID` | Channel ID where moderation actions are logged                    |

### Optional

| Variable                          | Default      | Description                                                                                                                            |
| --------------------------------- | ------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| `POSTGRES_DB`                     | `moddingway` | PostgreSQL database name                                                                                                               |
| `POSTGRES_PORT`                   | `5432`       | PostgreSQL port                                                                                                                        |
| `NOTIFY_CHANNEL_ID`               | -            | Channel ID for user-facing bot notifications (falls back to `MOD_LOGGING_CHANNEL_ID` if unset)                                         |
| `MODDINGWAY_ENVIRONMENT`          | `local`      | Environment label (`local` or `prod`). Controls log level and whether prod hardcoded values are used.                                  |
| `INACTIVE_FORUM_CHANNEL_ID`       | -            | Forum channel ID watched by automod to archive inactive threads                                                                        |
| `INACTIVE_FORUM_DURATION`         | -            | Inactive thread lifetime in days (no default; automod skipped if unset)                                                                |
| `PF_RECRUITMENT_CHANNEL_ID`       | -            | Text channel ID monitored by automod for old message deletion                                                                          |
| `PF_RECRUITMENT_CHANNEL_DURATION` | -            | Lifetime of messages in the PF recruitment channel (minutes)                                                                           |
| `PTC_EVENT_FORUM_ID`              | -            | Forum channel ID for PTC events (local mode only; hardcoded in prod)                                                                   |
| `PTC_EVENT_FORUM_DURATION`        | -            | PTC event forum thread lifetime (days)                                                                                                 |
| `EVENT_BOT_ID`                    | -            | Raid Helper bot ID (local mode only; hardcoded in prod)                                                                                |
| `EVENT_WARN_CHANNEL`              | -            | Channel ID for event warnings (local mode only; hardcoded in prod)                                                                     |
| `STICKY_ROLE_ARRAY`               | -            | Python list literal of role IDs stripped/restored on exile (local mode only, e.g. `[123, 456]`). In prod, hardcoded in `constants.py`. |

---

## findingway (`services/findingway`)

Uses a `.env` file (loaded via `godotenv` if present; falls back to system env).

### Required

| Variable        | Description       |
| --------------- | ----------------- |
| `DISCORD_TOKEN` | Discord bot token |

### Optional

| Variable | Default | Description                                                                           |
| -------- | ------- | ------------------------------------------------------------------------------------- |
| `ONCE`   | `false` | If set to any non-`false` value, runs one scrape cycle and exits (useful for testing) |

### Config file (not env)

| File          | Description                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `config.yaml` | **Required.** Defines which Discord channels map to which FFXIV duties and data centres. Loaded from `./config.yaml` relative to the binary. |

---

## clearingway (`services/clearingway`)

Uses a `.env` file (loaded via `godotenv` if present; falls back to system env).

### Required

| Variable               | Description                                                                |
| ---------------------- | -------------------------------------------------------------------------- |
| `ENV`                  | Environment type. Must be exactly `development` or `production`            |
| `CONFIG_PATH`          | Path to the encounter config directory (contains per-encounter JSON files) |
| `FFLOGS_CLIENT_ID`     | FFLogs API OAuth client ID                                                 |
| `FFLOGS_CLIENT_SECRET` | FFLogs API OAuth client secret                                             |
| `DISCORD_TOKEN`        | Discord bot token                                                          |

> **Note:** The FFLogs integration is currently incomplete (`internal/broken/`). `FFLOGS_CLIENT_ID` and `FFLOGS_CLIENT_SECRET` are required by the env loader but not yet used in production code paths.

### Optional

| Variable                | Default | Description                                                                      |
| ----------------------- | ------- | -------------------------------------------------------------------------------- |
| `DISCORD_TEST_GUILD_ID` | -       | Guild ID to register commands against in dev (skips global command registration) |

---

## authingway (`services/authingway`)

Configured via ASP.NET Core's appsettings + environment variable override system. When run via Aspire (`services/apphost`), the database connection string is **injected automatically** with no manual config needed for local dev.

### Required (production / standalone)

| Variable                               | Description                                                   |
| -------------------------------------- | ------------------------------------------------------------- |
| `ConnectionStrings__DefaultConnection` | PostgreSQL connection string (auto-injected by Aspire in dev) |
| `ASPNETCORE_ENVIRONMENT`               | ASP.NET Core environment (`Development` / `Production`)       |

### Optional

| Variable                      | Description                                               |
| ----------------------------- | --------------------------------------------------------- |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | OTLP endpoint for OpenTelemetry traces and metrics export |

---

## tests/e2e (`tests/e2e`)

Copy `.env.example` -> `.env` before running E2E tests.

### Required

| Variable                |     |
| ----------------------- | --- |
| `DISCORD_CLIENT_ID`     | -   |
| `DISCORD_CLIENT_SECRET` | -   |
| `DISCORD_BOT_TOKEN`     | -   |
| `JWT_SECRET`            | -   |
| `AUTH_SECRET`           | -   |
