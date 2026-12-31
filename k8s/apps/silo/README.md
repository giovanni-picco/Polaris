# Silo

Media server (films and series; audiobooks, ebooks and manga in beta) reading the media library filled by the [arr-stack](../arr-stack/README.md). Pre-1.0: configuration and migrations may still change.

| | |
| --- | --- |
| **Namespace** | `silo` |
| **Image** | `ghcr.io/silo-server/silo-server`, run without root (`command: silo`, UID 1000) |
| **URL** | `https://silo.${CLUSTER_DOMAIN}` |
| **Auth** | SSO only, OIDC with authentik (`silo.auth.oidc` plugin). Passwords off; the Owner stays as break-glass |
| **Email** | SMTP through Brevo (`smtp-relay.brevo.com:587`, STARTTLS), from `no_reply@${CLUSTER_DOMAIN}`, same as authentik |
| **Database** | CloudNativePG `silo-pg` (PostgreSQL 18 + pgvector), backed up with [`cnpg-backup`](../../components/README.md#cnpg-backup) |
| **Config** | `silo-config` (10 Gi, plugins, artwork), backed up with [`volsync`](../../components/README.md#volsync) daily at 04:45 |
| **Media** | NFS `${NAS_DOMAIN}:/volume1/media/media`, mounted read-only at `/mnt/media` |
| **GPU** | `gpu.intel.com/i915: 1` from the [Intel GPU plugin](../../infra/intel-gpu-plugin/README.md) |
| **Plugins** | `silo.auth.oidc` (SSO), `silo.autoscan.arr` (Sonarr/Radarr autoscan), installed from the deployment document |
| **Secrets** | `silo-secret` (`SECRET_KEY`), `silo-config` (deployment document with the OIDC client) and `smtp-cred` (Brevo SMTP, the same Bitwarden items as authentik) from Bitwarden |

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

4. Sign in once through authentik and check that it works (use a private window).
5. Admin > Sign-in & Security > Sign-in > **Silo passwords**: turn off **Allow password sign-in**. The web sign-in page then goes straight to authentik, because it is the only option left.

Step 5 cannot be done from the deployment document or an env variable: Silo only offers it in the admin UI. The setting lives in the database, so it survives restarts and is covered by the `cnpg-backup` backup.

Members of `admins` become Silo admins; any other authentik user allowed by the application gets an account on first sign-in.

**Break-glass:** the Owner keeps its password even with password sign-in off. If SSO breaks, `https://silo.${CLUSTER_DOMAIN}/login?local=1` shows the password form. If no admin can sign in at all:

```sh
kubectl -n silo exec deploy/silo -- silo auth local-login enable
```

Add `-user <name>` for one account. Add `-temporary-password` for an account created through SSO: the command prints a temporary password once.

## Email

Outgoing mail (invitations, notifications) uses the `SILO_SMTP_*` variables in `app/deployment.yaml`, with the same Brevo relay and sender as authentik. Username and password come from `smtp-cred`.

## Autoscan (Sonarr/Radarr)

The `silo.autoscan.arr` plugin is installed from the deployment document. It reads Sonarr and Radarr import and rename history and makes Silo rescan only what changed. The `arr-stack` NetworkPolicy lets the `silo` namespace reach Sonarr (8989) and Radarr (7878).

The connections cannot be declared in the deployment document: the plugin has no config fields, and Silo keeps the URL and API key in its database. Set them once in the admin UI:

1. Admin > Autoscan > Settings > **Connections** > **Add connection**, once per service:
   - Sonarr: `http://sonarr.arr-stack.svc.cluster.local:8989`
   - Radarr: `http://radarr.arr-stack.svc.cluster.local:7878`
   - API key: the Bitwarden item behind `sonarr-secrets` / `radarr-secrets` in `arr-stack`.
2. **Test connection**, then save.
3. Admin > Autoscan > **Sources**: add a source for each connection, with a path rewrite from `/data/media` (the NAS as Sonarr/Radarr see it) to `/mnt/media` (as Silo sees it).

If an API key is rotated in Bitwarden, update it here too.
