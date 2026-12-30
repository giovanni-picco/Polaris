# Silo

Media server (films and series; audiobooks, ebooks and manga in beta) reading the same library as [Jellyfin](../jellyfin/README.md). Pre-1.0: configuration and migrations may still change.

| | |
| --- | --- |
| **Namespace** | `silo` |
| **Image** | `ghcr.io/silo-server/silo-server`, run without root (`command: silo`, UID 1000) |
| **URL** | `https://silo.${CLUSTER_DOMAIN}` |
| **Auth** | Owner account (local) + OIDC with authentik (`silo.auth.oidc` plugin) |
| **Database** | CloudNativePG `silo-pg` (PostgreSQL 18 + pgvector), backed up with [`cnpg-backup`](../../components/README.md#cnpg-backup) |
| **Config** | `silo-config` (10 Gi, plugins, artwork), backed up with [`volsync`](../../components/README.md#volsync) daily at 04:45 |
| **Media** | NFS `${NAS_DOMAIN}:/volume1/media/media`, mounted read-only at `/mnt/media` |
| **GPU** | `gpu.intel.com/i915: 1` from the [Intel GPU plugin](../../infra/intel-gpu-plugin/README.md) |
| **Secrets** | `silo-secret` (`SECRET_KEY`) and `silo-config` (deployment document with the OIDC client) from Bitwarden |

## Structure

| Folder | Flux Kustomization | Content |
| --- | --- | --- |
| `database/` | `apps-silo-database` | CNPG `Cluster` + `cnpg-backup` component |
| `app/` | `apps-silo-app` | Deployment, ExternalSecrets, Ingress, media volume + `volsync` component |

- The image is the "omnibus" one, but it is started with `silo` as the command, so the bundled PostgreSQL, Redis and s6 supervisor do not run. Redis is only needed for Watch Party.
- `vector`, `pg_trgm` and `citext` are created by CNPG at bootstrap: `vector` needs a superuser.
- `POSTGRES_TUNE=off`: Silo would otherwise try `ALTER SYSTEM` on the database.
- Only the web port (8080) is exposed. The Jellyfin-compatible (8096) and Audiobookshelf-compatible (13378) APIs are not.

## Single sign-on

The OIDC plugin is installed and configured at startup from the deployment document (`SILO_CONFIG_FILE`), rendered by the `silo-config` ExternalSecret. The fields it declares are read-only in the admin UI; change them here.

1. In authentik: **OAuth2/OpenID Provider**, confidential client, slug `silo`, a signing key selected, redirect URI `https://silo.${CLUSTER_DOMAIN}/api/v2/auth/oauth/callback`. Then an **Application** bound to it.
2. Store client ID and secret in Bitwarden and reference them in `app/external-secrets.yaml`.
3. On first start, complete onboarding at `https://silo.${CLUSTER_DOMAIN}` to create the **Owner**: SSO only becomes available once the Owner exists.

Members of `admins` become Silo admins; any other authentik user allowed by the application gets an account on first sign-in. If SSO breaks, `/login?local=1` shows the password form.
