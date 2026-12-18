# DARKSTAR-MEDIA Roadmap

DARKSTAR-MEDIA follows the completion-first model:

    NOW -> NEXT -> LATER -> REJECT

## NOW

Maintain and document the working platform:

- Jellyfin playback and library management
- Seerr discovery and requests
- Radarr movie automation
- Sonarr television automation
- Prowlarr integration
- qBittorrent transfer layer
- Recyclarr quality policy
- Bazarr forced-subtitle policy
- Trailarr trailer automation
- Vanguarr recommendation infrastructure
- Git-based infrastructure documentation

Continue accumulating genuine Jellyfin viewing history before judging
Vanguarr personalization.

## Parallel development — custom media application

Development of a custom viewing application is already underway. The intended scope is movies, television series and TV services through a unified household viewing experience. Validate playback integration, authentication, device compatibility and authorized IPTV/EPG support before claiming operational acceptance. Retain existing working playback clients during development.

## NEXT

Operational improvements:

- validate Vanguarr personalization with real viewing history
- validate recommendation views in Jellyfin
- use Vanguarr decision dry-runs before any automatic requests
- integrate Unpackerr
- reconcile existing Cleanuparr deployment with portable source; do not assume configuration parity
- evaluate approved health monitoring through [AUTO-01](https://github.com/scott-renny/darkstar-labs/blob/main/docs/automation-platform.md) (Kestra Core OSS selected, deployment pending); n8n retired by owner decision, physical decommissioning unverified
- add useful failure notifications
- improve household account experience
- maintain repository validation CI
- evaluate image version pinning and verified service health checks

## LATER

Infrastructure evolution:

- migrate to [DARKSTAR-HOST-01](https://github.com/scott-renny/darkstar-labs/blob/main/docs/host-01-scope.md) after recovery and target acceptance; centralized shared-service and SOC/security hosting is planned
- validate hardware acceleration against the actual target GPU
- validate Jellyfin playback on all household TVs
- evaluate authorized IPTV and EPG integration
- evaluate one controlled media optimization platform
- evaluate Jellyfin-aware library lifecycle management
- assess future household integrations only when required
- expand dashboards and telemetry
- automate safe repository synchronization

## REJECT / NOT CURRENTLY REQUIRED

Hestia does not currently require:

- a dedicated physical Hestia server
- a Usenet stack
- music automation
- book or audiobook automation
- duplicate quality-policy platforms
- unnecessary standalone hardware

Cross-reference [DARKSTAR-LABS infrastructure and platform exercises](https://github.com/scott-renny/darkstar-labs/blob/main/docs/lab-catalogue.md#infrastructure-and-platform) for lab procedures, validation and evidence; retain media implementation and operational records here.

Services should be added because they solve an operational requirement,
not simply because they can be installed.
