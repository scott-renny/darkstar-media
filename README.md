<div align="center">

# DARKSTAR-MEDIA
### Self-hosted Media Automation · Library Policy · Delivery

[![Repository validation](https://github.com/scott-renny/darkstar-media/actions/workflows/validate.yml/badge.svg)](https://github.com/scott-renny/darkstar-media/actions/workflows/validate.yml)
![platform: Docker Compose](https://img.shields.io/badge/platform-Docker%20Compose-2563eb?style=flat-square)
![media: Jellyfin](https://img.shields.io/badge/media-Jellyfin-22d3ee?style=flat-square)

[Architecture](docs/ARCHITECTURE.md) · [DARKSTAR-LABS](https://github.com/scott-renny/darkstar-labs) · [Engineering dashboard](https://scott-renny.github.io/dashboard/) · [License](LICENSE)

</div>

[Engineering highlights](#engineering-highlights) · [Architecture](#architecture) · [Deploy and validate](#deploy-and-validate) · [Documentation](#documentation) · [Status and scope](#status-and-scope)

---

DARKSTAR-MEDIA (formerly Project Hestia) is the household media service domain of DARKSTAR SYSTEMS. The legacy deployment remains on Atlas v1; migration to DARKSTAR-HOST-01 is planned. Media is one domain of the [consolidated homelab and SOC/security host](https://github.com/scott-renny/darkstar-labs/blob/main/docs/host-01-scope.md). Existing Hestia runtime identifiers are retained.
This repository publishes its portable infrastructure definition and sanitized
Recyclarr policy. Accounts, API integrations, databases and media remain in the
deployment. Cloning the repository does not reproduce that application state.

## Engineering highlights

- Docker DNS keeps integrations independent of the host address.
- Configuration and bulk media use separate persistent host roots.
- Download and import services share `/data`; Jellyfin sees `/media` and `/transcode`.
- Recyclarr stores selected custom-format policy in Git and resolves API keys outside Git.
- Host paths and numeric identities are configured through an environment file.
- Validation checks repository hygiene, credentials, private addresses and Compose syntax.

## Custom media application — in development

A custom household media viewing application is already under development alongside DARKSTAR-MEDIA. Its intended purpose is to provide a unified viewing experience for movies, television series and TV services, including planned authorized IPTV and programme-guide integration. The application is a separate client-development effort, not an additional deployed service in this Compose definition. Playback integration, supported devices, authentication and release readiness remain subject to implementation and validation.

## Architecture

```mermaid
flowchart LR
  U[Household] --> S[Seerr]
  U --> J[Jellyfin]
  subgraph H[Docker bridge: hestia]
    S --> R[Radarr / Sonarr]
    R -->|search| P[Prowlarr]
    P --> F[FlareSolverr]
    R -->|submit / monitor| Q[qBittorrent]
    RC[Recyclarr] -->|policy| R
    B[Bazarr] -->|API| R
    T[Trailarr] -->|API| R
    V[Vanguarr] -->|library / history| J
    V -->|requests when configured| S
  end
  Q -->|download| D[(Shared data root)]
  R -->|import| D
  B -->|subtitles| D
  T -->|trailers| D
  D -->|media mount| J
```

The editable diagram source is [architecture.mmd](docs/assets/architecture.mmd).
Arrows describe application integrations and data flow, not Compose startup dependencies.
See [architecture](docs/ARCHITECTURE.md) for network and persistence boundaries.

| Component | Role | Published host port |
| --- | --- | --- |
| Jellyfin | Playback, users and viewing state | 8096 |
| Seerr | Discovery and requests | 5055 |
| Radarr / Sonarr | Movie / television library management | 7878 / 8989 |
| Prowlarr | Indexer integration | 9696 |
| qBittorrent | Download client | 8080; 6881 TCP/UDP |
| FlareSolverr | Supporting indexer integration | None |
| Recyclarr | Custom-format policy synchronization | None |
| Bazarr | Subtitles | 6767 |
| Trailarr | Trailers | 7889 |
| Vanguarr | Recommendation infrastructure | 8000 |

Radarr and Sonarr search through Prowlarr, submit downloads to qBittorrent,
then import completed media. Jellyfin scans the imported library. Subtitle,
trailer and recommendation services integrate through application configuration.

## Deploy and validate

Target: Linux with Docker Engine and Compose v2. The supplied configuration
requires `/dev/dri` for Jellyfin and Trailarr; hardware acceleration also needs
application-side setup. Follow the [deployment guide](docs/DEPLOYMENT.md) before starting.

```bash
git clone https://github.com/scott-renny/darkstar-media.git
cd darkstar-media
./scripts/validate-repo.sh
```

Validation does not launch containers or access production credentials.
Published ports bind to all host interfaces by default. Restrict access using
deployment-level controls described in [security](docs/SECURITY.md).

## Documentation

| Guide | Contents |
| --- | --- |
| [Architecture](docs/ARCHITECTURE.md) | Service relationships, network and state boundaries |
| [Deployment](docs/DEPLOYMENT.md) | Host preparation, identities, configuration and startup |
| [Storage](docs/STORAGE.md) | Shared paths and migration constraints |
| [Media flow](docs/MEDIA-FLOW.md) | Requests, acquisition, import and enrichment |
| [Operations](docs/OPERATIONS.md) | Troubleshooting, controlled changes and host migration |
| [Security](docs/SECURITY.md) | Exposure, credentials and repository safeguards |
| [Recommendations](docs/RECOMMENDATIONS.md) | Current limitations and evaluation sequence |
| [Roadmap](docs/ROADMAP.md) | Current scope and future work |

## Status and scope

The existing project documentation reports an operational Atlas v1 deployment.
This v1.0 polish pass validates repository configuration, not live service health.
Recommendation quality remains unevaluated pending sufficient genuine viewing history.
Reverse proxy, TLS, remote access and monitoring are outside this Compose stack.
Independent backup and recovery are governed by the DARKSTAR-GRC disaster recovery plan; no current restore acceptance is claimed. IPTV and EPG integration are planned, not deployed by this definition.
Most images use mutable `latest` tags; deployments are not fully version-reproducible.

The project demonstrates container orchestration, filesystem and permission design,
API integration, configuration management, operational documentation and CI guardrails.
No benchmark or availability claims are made. Repository source is licensed under MIT; upstream applications retain their own licenses.

## December 13, 2026 repository review

All 19 publication files were screened for common credential signatures and relative file links; no matches or missing targets were detected in that scoped review. The Compose definition and runtime identifiers were preserved. Open assurance items: Docker-aware firewall exposure, protected application-state recovery, deployed image digests, service readiness, production/source reconciliation and target GPU compatibility. Custom client development and authorized IPTV/EPG acceptance remain separate. No live changes or new runtime tests were performed. Historical Git contents and upstream vulnerabilities/licenses were not comprehensively assessed.

## December 19, 2026 — legacy storage recovery

The Atlas external ext4 media volume experienced a USB disconnect and stale mount. Controlled offline repair and final five-pass verification succeeded; the original mount guard passed after remount. Docker, expected running containers and Hestia automation were restored; the read-only download audit succeeded. Owner-approved hardlink-aware cleanup reclaimed approximately 213 GiB (87 → 300 GiB free; 98% → 92% utilization). No new storage errors were reported in the sampled recovery windows. See [the incident and acceptance record](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-wired-network-and-storage-recovery-2026-12-19.md) and [storage notes](docs/STORAGE.md). USB reliability and independent application-state recovery remain open; HOST-01 migration is still planned.

## December 22, 2026 — legacy deployment maintenance

All 13 Hestia containers resumed after controlled Atlas reboot. Eight were updated individually with verified configuration recovery archives during maintenance; remaining configured images were retained after assessment. Trailarr migration preserved two profiles and 1,130 records under temporary read-only media protection; normal access restored. Cleanuparr dry-run and captured policies preserved; Notifiarr configuration confidentiality hardened. Application HTTP probes and database/policy checks passed within scope. Full playback, integration execution and independent restore remain open; media storage remains 92% used. [Sanitized maintenance acceptance](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-production-maintenance-2026-12-22.md).

## December 24, 2026 — storage right-sizing

December 24 interim storage optimization: 1,042.916 GiB (1.019 TiB) comparable net logical media reduction after counted additions; external volume utilization 92% → 63% (rounded df, ~300 GiB → 1.4 TiB available). Six of eight series and all 450 original oversized movie candidates accounted for; 37 episode mappings pending. Zero failed systemd units at checkpoint. Independent recovery, playback and final capacity reconciliation remain open. [Storage notes](docs/STORAGE.md) · [Engineering evidence](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-storage-optimization-2026-12-24.md).
