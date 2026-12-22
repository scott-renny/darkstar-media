# DARKSTAR-MEDIA Operations

## Production and Repository Separation

The live deployment currently resides at:

    /opt/hestia/compose

The Git repository resides at:

    /opt/hestia/repo

Repository development therefore does not directly modify the running
Hestia platform.

## Check Containers

From the production deployment:

    cd /opt/hestia/compose
    docker compose ps

## View Logs

All Hestia services:

    docker compose logs --tail=100

A single service:

    docker compose logs --tail=100 jellyfin

Follow logs:

    docker compose logs -f jellyfin

## Restart a Service

Example:

    docker compose restart jellyfin

## Repository Validation

Before committing infrastructure changes:

    cd /opt/hestia/repo
    ./scripts/validate-repo.sh

## Production Change Rule

Repository changes should be validated before equivalent changes are
applied to the live deployment.

Production application databases, API credentials and runtime state
must not be copied into Git.

## Troubleshooting Model

Troubleshooting should proceed from the dependency closest to the
failure.

For a request pipeline:

    Request layer
        ->
    Radarr / Sonarr
        ->
    Prowlarr
        ->
    Download client
        ->
    Import
        ->
    Filesystem
        ->
    Jellyfin

Container logs and application APIs should be used to identify the
specific failing layer rather than restarting the entire stack.

## Controlled changes

Before changing production, record its Compose definition, environment and deployed
image digests in protected storage. Review upstream release notes and validate the
candidate with `docker compose config --quiet` to avoid displaying expanded secrets.
Pull and recreate only the intended services in a maintenance window.
`docker compose restart` does not apply changed Compose settings or new images.

Check container status, logs, API connectivity and a request/import/playback sample.
Database migrations can prevent returning safely to an older image; assess this
before upgrades. Avoid `down -v` during routine operations.

Independent recovery planning belongs to DARKSTAR-GRC. Before migration, verify protected application-state backups and restoration; no current recovery acceptance is claimed by this repository.

## Host migration

Stop the old stack before final state transfer. Preserve ownership and media layout,
set the new storage roots, rediscover GPU groups and validate the new environment.
Start on the target, verify the complete workflow and update external access controls.
Retain the old host/state for rollback until verification completes. Avoid running
both hosts against the same writable application state.

The repository rebrand does not change existing runtime paths or names. Confirm actual deployed services, versions and configuration before migrating to DARKSTAR-HOST-01. Preserve the existing host until target playback, requests, imports and recovery are accepted.

## December 19 incident lessons

For a storage-triggered outage, check the mount identity, kernel errors and guard before restarting Docker. Quiesce scheduled readers and writers before normal unmount; assess hardware and filesystem offline, obtain approval before filesystem repair or deletion, verify the filesystem and mount guard, then restore containers and scheduled services. Never bypass the mount guard to make failed services start. Confirm hardlink counts across source and library before estimating reclaimable space; unmonitor the intended series and remove only approved files, then refresh the library and verify space. Preserve unrelated items. The December 19 read-only download audit recovered without script changes. See [scoped evidence](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-wired-network-and-storage-recovery-2026-12-19.md); backup/restore and full application acceptance remain separate.

## December 20 — transactional firewall maintenance

The Atlas operational firewall implementation now uses prevalidated, serialized, per-address-family transactions to replace its owned chain while retaining unrelated rules. The initial namespace candidate failed unrelated-rule preservation and was corrected; final regression and targeted rollback passed. IPv4 and IPv6 filter policy listings were unchanged, all 21 observed containers were running, and operational/repository working/staging script copies were reconciled without reapplying rules or restarting Docker. See [sanitized Atlas evidence](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-monitoring-firewall-2026-12-20.md). Host-specific scripts and details remain on the operational host/private records, not this public repository. Confirm actual Docker/UFW lifecycle and authorized/denied paths under separate approved testing; local reachability and container state alone are not application or access-control acceptance.

## December 22 — targeted update acceptance

Use pulled candidate image identity and compare it with the actual running image; do not compare unrelated registry manifest and local image digests. Capture the specific configuration while stopped before migration. Validate database integrity and automation policy (including dry-run); preserve read-only storage during uncertain migration, and restore normal write access only after explicit acceptance. This session validated eight Hestia updates, expected mounts and post-reboot container state. Historical recovery storage was retained; temporary archives and rollback images were retired after acceptance. Independent backup/restore and playback/automation end-to-end tests still required. [Sanitized maintenance acceptance](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-production-maintenance-2026-12-22.md).
