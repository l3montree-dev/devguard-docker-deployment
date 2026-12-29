# Changelog

All notable changes to the DevGuard Docker deployment are documented here.

This repository follows DevGuard's shared [versioning policy](VERSIONING.md): its major/minor version tracks the `devguard` and `devguard-web` minor version it is meant to be deployed with.

For API and web frontend changes see the [main DevGuard CHANGELOG](https://github.com/l3montree-dev/devguard/blob/main/CHANGELOG.md).

## [v1.22.0] — 2026-12-29

### Changed

- Bumped default DevGuard image versions: `devguard` / `postgresql` / `kratos` to `v1.22.0`, `devguard-web` to `v1.22.0`

---

## [v1.21.0] — 2026-12-23

### Changed

- Bumped default DevGuard image versions: `devguard` to `v1.21.0`, `devguard-web` to `v1.21.0`
- New setups show the email verification screen after sign up and profile changes if `KRATOS_VERIFICATION_ENABLED=true`. The guided setup downloads the Kratos config with these hooks and keeps an existing `kratos.yml`, so existing deployments have to copy the `show_verification_ui` hooks from [`kratos.example.yml`](https://github.com/l3montree-dev/devguard/blob/main/.kratos/kratos.example.yml) themselves.

### Upgrade notes

- **Back up the database before upgrading.** Several API migrations rewrite or delete existing data, e.g. compliance postures, VEX rules, labels and ticket thresholds. This release also contains breaking API changes, see the [main DevGuard CHANGELOG](https://github.com/l3montree-dev/devguard/blob/main/CHANGELOG.md).
- Run `docker compose pull` before restarting: `KRATOS_TAG` stays at `v26.2.0`, but the tag points to a newer build.
- **GitHub integration:** `compose.yaml` does not configure it. If you added it to the `devguard-api` service yourself, enable `Request user authorization (OAuth) during installation` in your GitHub App and set `GITHUB_CLIENT_ID` and `GITHUB_CLIENT_SECRET`, otherwise connecting an installation fails. `GITHUB_WEBHOOK_SECRET` is now required, without it all GitHub webhooks are rejected. See [Create a GitHub App for Self-Hosted DevGuard](https://docs.devguard.org/how-to-guides/integrations/github/self-hosted-github-app/).
- The exploitability exchange stays off, because `compose.yaml` does not set `INSTANCE_PRIVATE_KEY_PATH`. Without it, no VEX rules are shared with other instances and no shared VEX datasets are downloaded.

---

## [v1.20.2] — 2026-12-07

### Changed

- Bumped default DevGuard image versions: `devguard` / `postgresql` / `kratos` to `v1.20.3`, `devguard-web` to `v1.20.3`

---

## [v1.20.1] — 2026-12-07

### Changed

- Bumped default DevGuard image versions: `devguard` / `postgresql` / `kratos` to `v1.20.2`, `devguard-web` to `v1.20.3`

---

## [v1.20.0] — 2026-11-25

### Changed

- Bumped default DevGuard image versions: `devguard` / `postgresql` / `kratos` to `v1.20.0`, `devguard-web` to `v1.20.0`

---

## [v1.19.0] — 2026-11-17

### Changed

- Bumped default DevGuard image versions: `devguard` to `v1.19.0`, `devguard-web` to `v1.19.0`, `postgresql` to `16.16`
- `compose.configure.yaml` pins the `oven/bun` image of the guided setup to `1.4.4`. The `.env` file does not exist yet when the setup runs, so `BUN_TAG` could not be resolved.

### Upgrade notes

- The API migrates the primary keys of asset versions and artifacts to single `uuid` columns, adds the `vuln_state_intervals` table and removes duplicated license risk events. Back up the database before upgrading.
- Release pages were removed from the web frontend, and the release risk history is no longer calculated.

---

## [v1.18.0] — 2026-11-06

v1.18.0 of this repository was never released. Everything below is included in v1.19.0.

### Changed

- Bumped default DevGuard image versions: `devguard` to `v1.18.2`, `devguard-web` to `v1.18.0`
- The API no longer requires the `pg_semver` PostgreSQL extension. Its migrations drop the `semver_introduced` and `semver_fixed` columns of `affected_components` and `malicious_affected_components` and re-add them as `bytea`.
- The API sends its anonymous telemetry ping daily instead of once on startup.

### Added (API)

- Dependency proxy rules are written as CEL expressions, and the proxy now also serves Alpine packages. The Alpine package index is signed with a per-secret key, which existing secrets receive through a backfill migration.

### Fixed (API)

- Out-of-memory kills during the hourly vulnerability scan on dependency graphs with many shared dependencies (v1.18.1).

---

## [v1.17.0] — 2026-10-26

### Added

- SLSA build provenance signing: the guided setup (`dev/setup.ts`) now generates an EC (prime256v1) signing key at `slsa-private-key.pem` next to the app-side encryption key. Existing keys are kept on re-runs. Keep the key stable — verifiers trust signatures made with its public key.
- New SLSA settings in `.env.example` and passed to the `devguard` service in `compose.yaml`:
  - `SLSA_PRIVATE_KEY_PATH` (defaults to `/keys/slsa-private-key.pem`)
  - `SLSA_OIDC_TRUSTED_ISSUERS` (optional) — comma-separated OIDC issuers whose CI workload identity tokens are accepted. Empty accepts every https issuer.
  - `SLSA_OIDC_AUDIENCE` (optional) — defaults to `DEVGUARD_API_URL` and must match `devguard_api_url` of the CI components.
  - `SLSA_REKOR_URL` (optional) — Rekor transparency log the signed provenance is uploaded to. Empty disables the upload.
- `riverui` service: dashboard for the API's background job queue. It can cancel, retry and delete jobs, so it is not exposed by default; the commented-out port mapping binds to `127.0.0.1:4040` only (e.g. for access through an SSH tunnel).
- `API_URL` is now passed to the `devguard` service (set to `DEVGUARD_API_URL`).

### Upgrade notes

- Existing deployments: re-run the guided setup to generate the SLSA signing key, otherwise the API cannot find `SLSA_PRIVATE_KEY_PATH`. Copy the new SLSA variables from `.env.example` into your `.env`.
- `riverui` builds its database URL from `POSTGRES_DEVGUARD_PASSWORD`, so the password must not contain URL-reserved characters.

---

## [v1.16.1] — 2026-10-11

### Changed

- Bumped default DevGuard image versions: `devguard` to `v1.16.1`, `devguard-web` to `v1.16.1`

---

## [v1.15.0] — 2026-10-01

### Changed

- Bumped default DevGuard image versions: `devguard` / `postgresql` / `kratos` to `v1.15.0`, `devguard-web` to `v1.15.0`

---

## [v1.14.1] — 2026-09-19

### Changed

- Bumped default DevGuard image versions: `devguard` to `v1.14.2`, `devguard-web` to `v1.14.1`

---

## [v1.14.0] — 2026-09-17

### Changed

- Bumped default DevGuard image versions: `devguard` / `postgresql` / `kratos` to `v1.14.0`, `devguard-web` to `v1.14.0`

---

## [v1.13.4] — 2026-09-11

### Changed

- Bumped default DevGuard image versions: `devguard` / `postgresql` / `kratos` to `v1.13.7`, `devguard-web` to `v1.13.2`

---

## [v1.13.3] — 2026-09-08

### Changed

- Bumped default DevGuard image versions: `devguard` / `postgresql` / `kratos` to `v1.13.6`, `devguard-web` to `v1.13.2`

---

## [v1.13.2] — 2026-09-08

### Changed

- Bumped default DevGuard image versions: `devguard` / `postgresql` / `kratos` to `v1.13.4`, `devguard-web` to `v1.13.2`

---

## [v1.13.1] - 2026-08-31

### Changed

- `kratos` and `kratos-migrate` now use l3montree's own Kratos image (`ghcr.io/l3montree-dev/devguard/kratos`) instead of the upstream `oryd/kratos` image
- Replaced the `ORY_KRATOS_TAG` environment variable with `KRATOS_TAG` to select the new image's tag

## [v1.13.0] - 2026-08-24

First release of this dedicated deployment repository, replacing the `docker-compose.yaml` / `docker-compose-try-it` setup previously maintained inside the main [devguard](https://github.com/l3montree-dev/devguard) repository. Versioned as v1.13.0 to align with the DevGuard v1.13.0 minor release per the [versioning policy](VERSIONING.md).

### Added

- Standalone Compose-based deployment for DevGuard: PostgreSQL, Ory Kratos, `devguard-api`/`devguard-migrate`, `devguard-web`, and a bundled Traefik reverse proxy with TLS support
- `dev/setup.ts`, a `bun`-based configure script that generates secrets, Kratos config, and encryption keys on first run and performs a one-time VulnDB import, replacing the old ad hoc `container-setup.sh` script
- `DEPENDENCY_PROXY_CACHE_MAX_SIZE_MB` environment variable to size the dependency proxy's on-disk file cache (matches the shared dependency-proxy cache introduced in devguard v1.13.0)

### Changed

- Compose project uses a static project name (`devguard`) so volume names no longer depend on the directory the repo was cloned into
- Improved and hardened the Traefik configuration
- README updated with clone instructions and an updated `devguard-maint` Helm release workflow matching this Docker-based deployment
