# arr-stack

Media automation: finds, downloads and renames movies and series, which [Jellyfin](../jellyfin/README.md) then serves. Requests come from [Seerr](../seerr/README.md).

| | |
| --- | --- |
| **Namespace** | `arr-stack` |
| **Media** | NFS from the NAS (`${NAS_DOMAIN}:/volume1/media`) |
| **Config volumes** | one per app, backed up with the [`volsync` component](../../components/README.md#volsync) |
| **Network** | default-deny ingress; Traefik, Prometheus, Seerr and Silo (to Sonarr/Radarr) are allowed in |

```mermaid
flowchart LR
    seerr([Seerr]) --> sonarr & radarr
    silo([Silo]) -->|autoscan| sonarr & radarr
    prowlarr[Prowlarr] -->|indexers| sonarr[Sonarr] & radarr[Radarr]
    prowlarr -->|Cloudflare| byparr
    prowlarr -->|Torznab| mircrew[mircrewrr]
    mircrew -->|Cloudflare| byparr[Byparr]
    sonarr & radarr -->|downloads| qbit[qBittorrent<br/><sub>+ gluetun VPN</sub>]
    qbit --> nas[(NAS media)]
    sonarr & radarr -->|import| nas
```

## Apps

| App | URL | Auth | Config volume (UID) | Backup at |
| --- | --- | --- | --- | --- |
| Sonarr | `sonarr.${CLUSTER_DOMAIN}` | forward-auth | `sonarr-config` (911) | 04:25 |
| Radarr | `radarr.${CLUSTER_DOMAIN}` | forward-auth | `radarr-config` (911) | 04:20 |
| Prowlarr | `prowlarr.${CLUSTER_DOMAIN}` | forward-auth | `prowlarr-config` (911) | 04:10 |
| qBittorrent | `qbittorrent.${CLUSTER_DOMAIN}` | forward-auth | `qbittorrent-config` (1000) | 04:15 |
| mircrewrr | `mircrewrr.${CLUSTER_DOMAIN}` (admin panel) | forward-auth + app login | `mircrewrr-data` (1000) | 04:30 |
| Byparr | internal only (`byparr:8191`) | — | — | — |

Forward-auth uses the `authentik` Middleware in `media/`, pointing to the `ak-outpost-traefik` outpost. The UID column is the user the VolSync mover runs as: it must match the owner of the files (linuxserver.io images write as `911`).

## Structure

Each app has its own Flux Kustomization (`apps-arr-stack-<app>`), so one failing app does not block the others.

| Folder | Content |
| --- | --- |
| `media/` | NFS PersistentVolumes/Claims (`media-root`, `media-media`, `media-torrents`), the forward-auth Middleware, the namespace NetworkPolicy. Apps mounting media depend on it |
| `<app>/` | Deployment, Service, Ingress, ExternalSecrets, `kustomization.yaml` with the VolSync component |

| Volume | NAS path | Mounted by |
| --- | --- | --- |
| `media-root` | `/volume1/media/` | Sonarr, Radarr (downloads and library on the same share, so imports are hardlinks) |
| `media-torrents` | `/volume1/media/torrents` | qBittorrent |
| `media-media` | `/volume1/media/media` | — (library only) |

## qBittorrent and the VPN

qBittorrent runs with a [gluetun](https://github.com/qdm12/gluetun) sidecar (native sidecar init container): all its traffic leaves through Private Internet Access (Netherlands). The gluetun firewall allows the pod, LAN and cluster ranges so the WebUI and the *arr apps keep working. PIA credentials come from Bitwarden.

Before the sidecar starts, the `gluetun-servers-update` init container runs `gluetun update` and writes a fresh server list to an `emptyDir` on `/gluetun`; the sidecar uses it when it is newer than the list built into the image, and refreshes it every 24h (`UPDATER_PERIOD`). Without it, a restart after PIA renumbers its servers loops on `TLS key negotiation failed` against dead IPs. If the update fails the pod still starts with the built-in list.

The WebUI has authentication disabled for every subnet (`AuthSubnetWhitelist=0.0.0.0/0`): access control relies entirely on authentik forward-auth at the Ingress.

## mircrewrr and Byparr

[mircrewrr](https://github.com/easly1989/mircrewrr) is a Torznab proxy for the MIRCrew forum (phpBB behind Cloudflare Turnstile). It gets Cloudflare cookies from [Byparr](https://github.com/ThePhaseless/Byparr), a FlareSolverr-compatible solver driving a real browser, then logs in to the forum. Byparr has no state; mircrewrr keeps cookies, cache and admin settings in `/app/data`.

- **Secrets** (`mircrewrr-secrets`, from Bitwarden): forum `username`/`password` and the Torznab `apikey`.
- **Prowlarr**: Indexers → Add → *Generic Torznab*, URL `http://mircrewrr.arr-stack.svc.cluster.local:9696/mircrew`, API Path `/api`, API Key = `apikey`, categories `2000,5000,5070,3000,7000`. No FlareSolverr tag needed.
- The mircrewrr image does not declare a user: the pod runs it as `1000:1000`. The image has only `latest` and commit tags, so it is pinned by digest and Renovate updates the digest.
- Byparr also replaces FlareSolverr for Prowlarr: Settings → Indexers → FlareSolverr proxy, Host `http://byparr.arr-stack.svc.cluster.local:8191/`.
- Byparr probes are TCP-only: `/health` opens a browser and takes ~20 s.

## Maintenance

- **Restore an app**: see the [VolSync runbooks](../../components/README.md#runbooks).
