# DARKSTAR-MEDIA Storage Architecture

## Configuration

Persistent application configuration defaults to:

    /opt/hestia/config

This contains application state for services such as Jellyfin, Radarr,
Sonarr, Prowlarr, Seerr, Bazarr, Trailarr and Vanguarr.

Production application state is not stored in this Git repository.

## Bulk Data

Bulk data defaults to:

    /srv/hestia/data

Current structure:

    /srv/hestia/data/
    ├── downloads/
    │   └── torrents/
    │       ├── movies/
    │       └── tv/
    ├── media/
    │   ├── movies/
    │   └── tv/
    └── transcode/

## Shared Data Path

Automation services use a common host data root and see it inside their
containers as:

    /data

Examples:

    /data/downloads/torrents/movies
    /data/downloads/torrents/tv
    /data/media/movies
    /data/media/tv

Consistent filesystem paths simplify imports and filesystem-efficient
operations.

## Jellyfin

Jellyfin receives media-oriented mounts:

    /media
    /transcode

It does not require the complete automation workspace.

## Portability

The repository supports:

    HESTIA_CONFIG_ROOT
    HESTIA_DATA_ROOT

This allows storage to move without rewriting the Compose definition.

## Import and recovery constraints

Matching paths remove the need for remote path mappings when the download client
and managers share this host layout. Hardlinks and atomic moves also require the
source and destination to be on the same filesystem and suitable permissions;
the shared mount alone does not guarantee them. Verify imports on the actual storage.
Jellyfin sees `/media`, not `/data/media`, so integrations must account for that path
difference. Confirm filesystem mounts before starting containers to avoid writing
into an empty mountpoint on the host root filesystem.

Existing HESTIA variables and paths are intentionally retained. Target storage sizing and recovery requirements remain subject to DARKSTAR-HOST-01 commissioning and the disaster recovery plan.

## December 19 recovery evidence

- Correct media volume UUID verified after USB re-enumeration; stale mount removed normally, journal replayed and allocation counters repaired offline. The final read-only check completed five passes with exit code 0; existing fstab and mount guard preserved.
- A single owner-approved replaceable series was unmonitored; seven residual download directories and the library's 161 multiply-linked files were reconciled before deletion. Individual sizes double-counted shared blocks. Joint `du` measurement estimated ~214 GiB; actual free space increased ~213 GiB after both paths were removed.
- 300 GiB available, 92% utilized after cleanup. This is scoped capacity and consistency evidence, not a full file-integrity or backup restore test. Preserve the guard; unresolved USB reliability and high utilization remain risks.

[Incident record](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-wired-network-and-storage-recovery-2026-12-19.md).

## December 24 interim capacity checkpoint

December 24 interim storage optimization: 1,042.916 GiB (1.019 TiB) comparable net logical media reduction after counted additions; external volume utilization 92% → 63% (rounded df, ~300 GiB → 1.4 TiB available). Six of eight series and all 450 original oversized movie candidates accounted for; 37 episode mappings pending. Zero failed systemd units at checkpoint. Independent recovery, playback and final capacity reconciliation remain open.

Use inode-deduplicated logical accounting separately from filesystem allocation. Preserve review manifests and exclude unverified replacements from savings. Owner-authorized permanent original-file removal means no original-file rollback exists; independent application-state recovery and representative playback remain unverified. The earlier 20 TB HOST-01 candidate will be reassessed before acquisition; no final disk size selected. [Sanitized engineering evidence](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-storage-optimization-2026-12-24.md).
