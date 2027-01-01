# NGINX + Brotli + PHP 8.4 FPM - Debian 13 (trixie-slim) Image

[![Daily CI](https://github.com/dgcosenza/nginx-docker/actions/workflows/daily.yml/badge.svg)](https://github.com/dgcosenza/nginx-docker/actions/workflows/daily.yml)
[![OpenSSF Scorecard Workflow](https://github.com/dgcosenza/nginx-docker/actions/workflows/scorecard.yml/badge.svg)](https://github.com/dgcosenza/nginx-docker/actions/workflows/scorecard.yml)
[![Gitleaks Secret Scan](https://github.com/dgcosenza/nginx-docker/actions/workflows/gitleaks.yml/badge.svg)](https://github.com/dgcosenza/nginx-docker/actions/workflows/gitleaks.yml)
[![Public Content Check](https://github.com/dgcosenza/nginx-docker/actions/workflows/public-check.yml/badge.svg)](https://github.com/dgcosenza/nginx-docker/actions/workflows/public-check.yml)
[![Static Security](https://github.com/dgcosenza/nginx-docker/actions/workflows/static-security.yml/badge.svg)](https://github.com/dgcosenza/nginx-docker/actions/workflows/static-security.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/dgcosenza/nginx-docker/badge)](https://scorecard.dev/viewer/?uri=github.com/dgcosenza/nginx-docker)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/17167/badge)](https://www.bestpractices.dev/projects/17167)

[![Trivy + Grype CVEs](https://img.shields.io/endpoint?url=https%3A%2F%2Fdgcosenza.github.io%2Fbadges%2Fnginx%2Fcves.json&logo=trivy&logoColor=white)](https://github.com/dgcosenza/nginx-docker/security/code-scanning)
[![Supply Chain: Cosign + SLSA L3 + SBOM](https://img.shields.io/endpoint?url=https%3A%2F%2Fdgcosenza.github.io%2Fbadges%2Fnginx%2Fsupply-chain.json)](https://github.com/dgcosenza/nginx-docker/attestations)
[![Rootless Runtime](https://img.shields.io/endpoint?url=https%3A%2F%2Fdgcosenza.github.io%2Fbadges%2Fnginx%2Frootless.json&logo=linux&logoColor=white)](https://github.com/dgcosenza/nginx-docker/blob/main/Dockerfile)
[![SBOM: SPDX + CycloneDX](https://img.shields.io/badge/SBOM-SPDX%20%2B%20CycloneDX-0A7BBB?logo=spdx&logoColor=white)](https://github.com/dgcosenza/nginx-docker/releases/latest)
[![Base OS](https://img.shields.io/badge/base-Debian%2013%20(trixie--slim)-A81D33?logo=debian&logoColor=white)](https://github.com/dgcosenza/nginx-docker/blob/main/Dockerfile)
[![Architectures](https://img.shields.io/badge/arch-amd64%20%7C%20arm64-007ec6?logo=linux&logoColor=white)](https://github.com/dgcosenza/nginx-docker#supported-architectures)
[![Healthcheck: CI Verified](https://img.shields.io/badge/healthcheck-CI%20verified-brightgreen?logo=docker&logoColor=white)](https://github.com/dgcosenza/nginx-docker#healthcheck)
[![Renovate Enabled](https://img.shields.io/badge/renovate-enabled-1A1F6C?logo=renovate&logoColor=white)](https://github.com/dgcosenza/nginx-docker/blob/main/renovate.json)
[![Dependabot Enabled](https://img.shields.io/badge/dependabot-enabled-025E8C?logo=dependabot&logoColor=white)](https://github.com/dgcosenza/nginx-docker/blob/main/.github/dependabot.yml)
[![Daily Rebuilds](https://img.shields.io/badge/rebuilds-daily-2088FF?logo=githubactions&logoColor=white)](https://github.com/dgcosenza/nginx-docker/actions/workflows/daily.yml)

[![Latest Release](https://img.shields.io/github/v/release/dgcosenza/nginx-docker?label=version&logo=github)](https://github.com/dgcosenza/nginx-docker/releases/latest)
[![Release Date](https://img.shields.io/github/release-date/dgcosenza/nginx-docker?label=released&logo=github)](https://github.com/dgcosenza/nginx-docker/releases/latest)
[![Last Commit](https://img.shields.io/github/last-commit/dgcosenza/nginx-docker?logo=github)](https://github.com/dgcosenza/nginx-docker/commits/main)
[![Docker Pulls](https://img.shields.io/docker/pulls/dgcosenza/nginx?logo=docker&logoColor=white)](https://hub.docker.com/r/dgcosenza/nginx)
[![Docker Image Size](https://img.shields.io/docker/image-size/dgcosenza/nginx/latest?logo=docker&logoColor=white)](https://hub.docker.com/r/dgcosenza/nginx)
[![Registries: Docker Hub + GHCR + GitLab](https://img.shields.io/badge/registries-Docker%20Hub%20%2B%20GHCR%20%2B%20GitLab-2496ED?logo=docker&logoColor=white)](https://github.com/dgcosenza/nginx-docker/pkgs/container/nginx)
[![Packaging License: MIT](https://img.shields.io/badge/packaging-MIT-blue?logo=opensourceinitiative&logoColor=white)](https://github.com/dgcosenza/nginx-docker/blob/main/LICENSE)
[![Upstream License](https://img.shields.io/badge/upstream-BSD--2--Clause-green?logo=opensourceinitiative&logoColor=white)](https://github.com/nginx/nginx/blob/master/docs/text/LICENSE)
[![GitHub Issues](https://img.shields.io/github/issues/dgcosenza/nginx-docker?logo=github)](https://github.com/dgcosenza/nginx-docker/issues)
[![FNX Labs Catalog](https://img.shields.io/badge/catalog-FNX%20Labs-0b1020?logo=githubpages&logoColor=white)](https://dgcosenza.github.io/)
[![Retention Policy](https://img.shields.io/endpoint?url=https%3A%2F%2Fdgcosenza.github.io%2Fbadges%2Fcatalog%2Fretention.json)](https://dgcosenza.github.io/#retention-policy)

> **What it is for (Web & Reverse Proxy):** High-performance web server, reverse proxy, and PHP 8.4 FPM application stack compiled from source with HTTP/3 (QUIC), Brotli compression, and headers-more.

A source-built **NGINX** (stable 1.30.x with **HTTP/3**, **Brotli**, and **PHP 8.4 FPM**) container image on **Debian 13 (`trixie-slim`)** with drop-in `/config` layout compatibility, maintained by **Daniel G. Cosenza from FNX Labs**.

- **Docker Hub:** [`dgcosenza/nginx`](https://hub.docker.com/r/dgcosenza/nginx)
- **GitHub Container Registry (GHCR):** [`ghcr.io/dgcosenza/nginx`](https://github.com/dgcosenza/nginx-docker/pkgs/container/nginx) (identical signed multi-arch digest)
- **GitLab Container Registry:** [`registry.gitlab.com/dgcosenza/containers/nginx`](https://gitlab.com/dgcosenza/containers/container_registry/13089876) (identical signed digest)
- **Source Repository:** [`dgcosenza/nginx-docker`](https://github.com/dgcosenza/nginx-docker)
- **Upstream Projects:** [NGINX](https://nginx.org/) (2-clause BSD), [`google/ngx_brotli`](https://github.com/google/ngx_brotli) (2-clause BSD), [PHP 8.4](https://www.php.net/)
- **Packaging License:** MIT (see [`LICENSE`](https://github.com/dgcosenza/nginx-docker/blob/main/LICENSE) and [`THIRD-PARTY-NOTICES.md`](https://github.com/dgcosenza/nginx-docker/blob/main/THIRD-PARTY-NOTICES.md))

---

## Overview

`dgcosenza/nginx` builds the latest official stable **NGINX** release from `nginx.org` alongside dynamic `ngx_brotli` modules (linked dynamically to Debian 13's `libbrotli1`) and Debian 13's **PHP 8.4 FPM** stack on fully upgraded `debian:trixie-slim`:

- **Drop-in `/config` compatibility:** Preserves `PUID`/`PGID` (user `abc`), `/config/nginx/nginx.conf` (included from `/etc/nginx/nginx.conf`), `/config/nginx/site-confs/*.conf`, `/config/nginx/ssl.conf`, `/config/keys/cert.{crt,key}`, `/config/php/php-local.ini`, `/config/php/www2.conf`, `/config/log/`, and `/config/www/`.
- **Built-in Brotli & PHP-FPM:** Ships `/etc/nginx/modules/10_http_brotli.conf` (`ngx_http_brotli_filter_module.so` + `ngx_http_brotli_static_module.so`) and `php-fpm8.4` listening on `127.0.0.1:9000` with common extensions (`apcu`, `bcmath`, `bz2`, `curl`, `gd`, `gmp`, `igbinary`, `intl`, `ldap`, `mbstring`, `memcached`, `msgpack`, `mysql`, `pgsql`, `redis`, `soap`, `sqlite3`, `xml`, `xsl`, `zip`).
- **Built-in config auto-reload:** Enable `AUTO_RELOAD=true` (or keep `DOCKER_MODS=linuxserver/mods:swag-auto-reload`) to watch `/config/nginx` via `inotifywait` and reload NGINX automatically after `nginx -t` validation - no external runtime mod downloads needed.
- **Hardened & CVE-gated (all severities with a fix):** Runs with `tini` as PID 1, compatible with `security_opt: no-new-privileges:true`, workers run as non-root `abc`, and every daily build enforces **0 fixable findings of any severity** in both Trivy and Grype.

---

## Current Versions

<!-- versions:start -->
| Component | Resolved Version |
| --- | --- |
| NGINX | `1.30.9` |
| ngx_brotli | `53e0fb5` |
| PHP-FPM | `8.4.29` |
| Base OS | `Debian 13.8 (trixie-slim)` |
| Architectures | `linux/amd64, linux/arm64` |
| Uncompressed size (per arch) | `amd64: 90.3 MB, arm64: 260.0 MB` |
| Last verified build (UTC) | `2027-01-01` |
| Published multi-arch digest | `dgcosenza/nginx@sha256:665127412526b97c9ebb8a714b10773fd7f2c29ab9165bad1b08d297a76e8f86` |
| GHCR mirror | `ghcr.io/dgcosenza/nginx@sha256:665127412526b97c9ebb8a714b10773fd7f2c29ab9165bad1b08d297a76e8f86` |
| GitLab mirror | `registry.gitlab.com/dgcosenza/containers/nginx@sha256:665127412526b97c9ebb8a714b10773fd7f2c29ab9165bad1b08d297a76e8f86` |
| Supply chain | Cosign OIDC signed + SPDX & CycloneDX SBOM attestations + SLSA Build L3 provenance |
| Security gate (Trivy + Grype on SBOM) | **0 fixable findings of any severity** (36 upstream-unfixed) |
<!-- versions:end -->

---

## Supported Tags

Identical signed multi-arch digests are published to **Docker Hub** (`dgcosenza/nginx`), **GHCR** (`ghcr.io/dgcosenza/nginx`), and **GitLab Container Registry** (`registry.gitlab.com/dgcosenza/containers/nginx`).

| Tag | Policy | Description |
| --- | --- | --- |
| `<version>-<YYYYMMDD>` (e.g. `1.30.8-20261124`) | **Immutable** | Date-stamped daily rebuild pinning the NGINX stable release and UTC build date. |
| `sha-<short>` | **Immutable** | Packaging repository Git commit tag. |
| `<version>` (e.g. `1.30.8`) | Moving | Latest verified Debian 13 rebuild of that NGINX release. |
| `latest` | Moving | Latest verified build tracking the newest official stable NGINX release. |

**Retention policy:** Floating/series tags (`latest`, version series) and GitHub Releases are kept indefinitely; current + 2 prior upstream versions are protected; daily `*-YYYYMMDD` snapshots are retained for **30 days** (min 14) and `sha-*` tags for **14 days** (min 7), pruned weekly on Sundays - see the [FNX Labs Retention & Cleanup Policy](https://dgcosenza.github.io/#retention-policy).

**Production pinning:** Pin by registry digest rather than pulling unpinned `:latest`:

```yaml
image: dgcosenza/nginx:latest@sha256:<digest>
```

---

## Supported Architectures

| Architecture | Status | Verification |
| --- | --- | --- |
| `linux/amd64` | **Published & natively tested** | Built, smoke-tested, Dive-gated, Syft/Trivy/Grype-scanned, and Cosign-signed on native x86_64 CI runners. |
| `linux/arm64` | **Published & natively tested** | Built, smoke-tested, Dive-gated, Syft/Trivy/Grype-scanned, and Cosign-signed on native ARM64 CI runners. |

Identical multi-arch OCI manifest digests are published to **Docker Hub** (`dgcosenza/nginx`), **GHCR** (`ghcr.io/dgcosenza/nginx`), and **GitLab Container Registry** (`registry.gitlab.com/dgcosenza/containers/nginx`), accompanied by automated signed [GitHub Releases](https://github.com/dgcosenza/nginx-docker/releases).
---

## Quick Start

### `docker run`

```bash
docker run -d \
  --name nginx \
  --restart unless-stopped \
  --security-opt no-new-privileges:true \
  -p 192.0.2.10:443:443 \
  -e PUID=1000 \
  -e PGID=1000 \
  -e TZ=Etc/UTC \
  -e AUTO_RELOAD=true \
  -v "$(pwd)/config:/config" \
  dgcosenza/nginx:latest
```

### Docker Compose

See [`docker-compose.example.yml`](https://github.com/dgcosenza/nginx-docker/blob/main/docker-compose.example.yml):

```yaml
services:
  nginx:
    image: dgcosenza/nginx:latest
    container_name: nginx
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    ports:
      - "192.0.2.10:443:443"
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Etc/UTC
      - AUTO_RELOAD=true
    volumes:
      - ./config:/config
    healthcheck:
      test: ["CMD-SHELL", "curl -sk -o /dev/null -w '%{http_code}' --max-time 5 https://127.0.0.1/ | grep -qE '^(200|301|302|401)$$'"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 30s
```

---

## Configuration

### Environment Variables

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `PUID` | No | `1000` | UID assigned to the `abc` NGINX/PHP-FPM worker user. |
| `PGID` | No | `1000` | GID assigned to the `abc` NGINX/PHP-FPM worker group. |
| `TZ` | No | `Etc/UTC` | Container timezone (IANA timezone name). |
| `AUTO_RELOAD` | No | `false` | Set `true` to watch `/config/nginx` with `inotifywait` and reload NGINX after `nginx -t` succeeds. Also activates automatically if `DOCKER_MODS` contains `auto-reload`. |

### Volumes, Ports, and UID/GID

| Path / Port | Mode / Owner | Purpose |
| --- | --- | --- |
| `/config/nginx/` | `PUID:PGID` | `nginx.conf`, `ssl.conf`, `worker_processes.conf`, `resolver.conf`, `real-ip.conf`, `dhparams.pem`, `site-confs/*.conf`. Existing files are never overwritten. |
| `/config/keys/` | `PUID:PGID` | TLS certificate (`cert.crt`) and private key (`cert.key`, auto-generated self-signed on fresh boot if absent). |
| `/config/php/` | `PUID:PGID` | `php-local.ini` (loaded into FPM & CLI) and `www2.conf` (appended to `[www]` pool overrides). |
| `/config/www/` | `PUID:PGID` | Default web root for static and PHP content. |
| `/config/log/` | `PUID:PGID` | `nginx/access.log`, `nginx/error.log`, `php/error.log`. |
| `80/tcp`, `443/tcp` | Container ports | HTTP and HTTPS listeners (bind explicitly to your LAN/proxy interface). |

---

## Healthcheck

```dockerfile
HEALTHCHECK --interval=30s --timeout=10s --start-period=30s --retries=3 \
    CMD ["sh", "-c", "curl -sk -o /dev/null -w '%{http_code}' --max-time 5 https://127.0.0.1/ | grep -qE '^(200|301|302|401)$'"]
```

Probes the local HTTPS endpoint and succeeds on HTTP `200`, `301`, `302`, or `401` (supporting HTTP Basic Auth default vhosts).

---

## Upgrading and Migrating from `lscr.io/linuxserver/nginx`

This image is designed as a drop-in replacement for existing `/config` volumes:

1. Back up `./config` and tag your outgoing image for rollback.
2. Test side-by-side against a **copy** of `./config` on non-conflicting loopback ports and run `docker exec <trial> nginx -t`.
3. Note: If any custom vhost relies on third-party dynamic NGINX modules other than `ngx_brotli` (such as Lua or RTMP), remove those directives or build with the extra module before cutover. Standard reverse-proxy, TLS, Brotli, HTTP Basic Auth, and PHP-FPM (`127.0.0.1:9000`) configurations work without changes.
4. Pin `image: dgcosenza/nginx:latest@sha256:<digest>` in Compose and recreate the service (`docker compose up -d nginx`).

---

## Supply-Chain Verification

Every published digest (multi-arch index and per-architecture manifests) across Docker Hub, GHCR, and GitLab Container Registry is keyless-signed with **Sigstore Cosign** (GitHub OIDC), attested with **SPDX** and **CycloneDX** SBOMs, and backed by **SLSA Build L3** provenance (`actions/attest-build-provenance`).

### Verify image signature with Cosign

```bash
cosign verify \
  --certificate-identity-regexp="^https://github\.com/dgcosenza/nginx-docker/\.github/workflows/daily\.yml@refs/heads/main$" \
  --certificate-oidc-issuer="https://token.actions.githubusercontent.com" \
  ghcr.io/dgcosenza/nginx:latest

# Or against Docker Hub (identical digest):
cosign verify \
  --certificate-identity-regexp="^https://github\.com/dgcosenza/nginx-docker/\.github/workflows/daily\.yml@refs/heads/main$" \
  --certificate-oidc-issuer="https://token.actions.githubusercontent.com" \
  dgcosenza/nginx:latest

# Or against GitLab Container Registry (identical digest):
cosign verify \
  --certificate-identity-regexp="^https://github\.com/dgcosenza/nginx-docker/\.github/workflows/daily\.yml@refs/heads/main$" \
  --certificate-oidc-issuer="https://token.actions.githubusercontent.com" \
  registry.gitlab.com/dgcosenza/containers/nginx:latest
```

### Verify SPDX / CycloneDX SBOM attestations and SLSA Build Provenance

```bash
cosign verify-attestation \
  --type spdxjson \
  --certificate-identity-regexp="^https://github\.com/dgcosenza/nginx-docker/\.github/workflows/daily\.yml@refs/heads/main$" \
  --certificate-oidc-issuer="https://token.actions.githubusercontent.com" \
  ghcr.io/dgcosenza/nginx@sha256:<arch-digest>

gh attestation verify oci://ghcr.io/dgcosenza/nginx:latest --owner dgcosenza
```

---

## Security

- **Vulnerability scan policy (all severities with a fix):** Every CI build runs **Trivy** (table, JSON, SARIF upload to Code Scanning, and blocking `--ignore-unfixed` gate) and **Grype** (`--only-fixed`, severity cutoff `negligible`, blocking gate), plus generates an **SPDX SBOM** (`sbom.spdx.json`) and provenance artifact. Publication is blocked on any fixable finding of any severity.
- **Current status:** **0 fixable vulnerabilities of any severity** across Debian 13 OS packages, PHP 8.4, and source-built NGINX.
- **Hardening:** `tini` PID 1, `no-new-privileges:true` compatible, worker processes drop to non-root `abc` (`PUID:PGID`), compilers excluded from runtime layer, `server_tokens off` and `expose_php = Off` in defaults.
- See [`SECURITY.md`](https://github.com/dgcosenza/nginx-docker/blob/main/SECURITY.md).

---

## Build Locally

```bash
git clone https://github.com/dgcosenza/nginx-docker.git
cd nginx-docker

docker buildx build \
  --platform linux/amd64 \
  --load \
  --build-arg BUILD_DATE="$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --build-arg IMAGE_REVISION="$(git rev-parse HEAD)" \
  -t dgcosenza/nginx:local \
  .
```

| Build Arg | Default | Purpose |
| --- | --- | --- |
| `NGINX_VERSION` | `1.30.8` | Official stable NGINX release from `nginx.org` (overridden daily by CI). |
| `NGX_BROTLI_COMMIT` | `53e0fb55f250f48fe80c0ddbf6c0f7103cdbaae1` | Pinned `google/ngx_brotli` commit SHA. |
| `DEBIAN_BASE` | `debian:trixie-slim` | Base OS image. |
| `BUILD_DATE` | `unknown` | RFC 3339 UTC build timestamp. |
| `IMAGE_REVISION` | `""` | Packaging repository Git SHA. |
| `IMAGE_SOURCE` | `https://github.com/dgcosenza/nginx-docker` | Source URL for OCI labels. |

---

## Update Policy

[`.github/workflows/daily.yml`](https://github.com/dgcosenza/nginx-docker/blob/main/.github/workflows/daily.yml) runs automatically every day at **04:31 UTC**, on pushes to `main`, on pull requests (verification only, without pushing), and via `workflow_dispatch`. Every scheduled run executes a seven-step automated pipeline (gated by `.github/workflows/public-check.yml`):

1. **Upstream check:** Resolves the latest official stable NGINX release from `nginx.org` and the `debian:trixie-slim` base digest, diffs against `versions.json`, and emits `upstream-changes.md`.
2. **No-cache rebuild:** Rebuilds `linux/amd64` with `--no-cache` on schedule, compiles NGINX + `ngx_brotli`, upgrades Debian 13 packages and PHP 8.4 security updates (`apt-get update && apt-get -y upgrade`), and generates an **SPDX SBOM** (`sbom.spdx.json`) and provenance artifact.
3. **Vulnerability fix and gate:** Runs **Trivy** (table, JSON, SARIF upload, blocking `--ignore-unfixed` gate) and **Grype** (blocking `--only-fixed` gate, severity cutoff `negligible`), diffs findings against the previous scan to record resolved CVEs, and retains reports for 90 days.
4. **Smoke test:** Runs [`tests/smoke.sh`](https://github.com/dgcosenza/nginx-docker/blob/main/tests/smoke.sh) to verify fresh `/config` initialization, `tini` PID 1, non-root `abc` NGINX and PHP-FPM workers, HTTPS 200, Brotli (`Content-Encoding: br`), PHP 8.4 execution, and a negative closed-port healthcheck test.
5. **Publish:** On non-PR builds when Docker Hub secrets are configured, publishes identical Cosign-signed `latest`, `<version>`, `<version>-<YYYYMMDD>`, and `sha-<short>` tags to Docker Hub, GHCR, and GitLab Container Registry and records the immutable digest.
6. **Automated documentation sync:** Commits updated `versions.json`, the README `Current Versions` block, and a dated `CHANGELOG.md` entry via `github-actions[bot]` with `[skip ci]` when content changes, then syncs Docker Hub overview and short description via `peter-evans/dockerhub-description`.
7. **Failure alerting:** If any step fails on `main` or a scheduled run, CI opens or updates a single GitHub issue labeled `ci-failure` with the failing job and run link, and automatically closes it on the next green run.

---

## Design Decisions

- **Source-built official stable NGINX (`1.30.x`) on Debian 13 (`trixie-slim`):** Avoids downgrading to Debian 13's distro-frozen `nginx 1.26.x` while retaining Debian 13 glibc, OpenSSL 3, PHP 8.4, and daily Debian Security updates.
- **Dynamically linked `ngx_brotli`:** Links `ngx_brotli` against Debian 13's `libbrotli1` rather than bundling static C sources so Debian Security patches apply automatically.
- **Built-in `inotifywait` auto-reload:** Eliminates third-party runtime container mod downloads while maintaining drop-in compatibility with existing `DOCKER_MODS` / `AUTO_RELOAD` Compose configurations.

---

## License

This repository follows a clear packaging-vs-upstream license split:

- **Container packaging, scripts, CI workflows, and documentation (`packaging: MIT`):** Licensed under the [MIT License](https://github.com/dgcosenza/nginx-docker/blob/main/LICENSE) - copyright **Daniel G. Cosenza from FNX Labs**.
- **Bundled upstream software - NGINX (`nginx/nginx`, plus `google/ngx_brotli` and Debian 13 PHP 8.4) (`upstream: BSD-2-Clause`):** [NGINX](https://nginx.org/) and [`google/ngx_brotli`](https://github.com/google/ngx_brotli) are licensed under the [2-Clause BSD License (`BSD-2-Clause`)](https://github.com/nginx/nginx/blob/master/docs/text/LICENSE); PHP 8.4 is licensed under the PHP License v3.01.

Full third-party notices are maintained in [`THIRD-PARTY-NOTICES.md`](https://github.com/dgcosenza/nginx-docker/blob/main/THIRD-PARTY-NOTICES.md). Release history is maintained in [`CHANGELOG.md`](https://github.com/dgcosenza/nginx-docker/blob/main/CHANGELOG.md).
