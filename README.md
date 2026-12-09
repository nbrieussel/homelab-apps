# homelab-apps

Personal apps deployed on the homelab cluster via ArgoCD (Firefly III first).
Kept separate from `IntegratedDynamic/gitops`, which holds the platform itself.

## Layout

- `bootstrap/` — the app-of-apps. The cluster's own bootstrap references it
  (`IntegratedDynamic/gitops`, `bootstrap/values.yaml`, entry `personal-apps`).
- `apps/<name>/` — one chart per app (`firefly-iii`: upstream chart +
  PostgreSQL + ExternalSecret + HTTPRoute).
- Secrets never live here (public repo): they are in OpenBao, declared in
  the infrastructure repo's `11-secrets/openbao/managed`.

## Single sign-on (the real Firefly instance)

The real instance sits behind the platform's authentik (forward-auth) and Firefly
signs the user in from the e-mail authentik sends (`remote_user_guard`), so there
is one login, not two. It is switched on in `bootstrap/values.yaml`
(`sso.enabled` plus the two `AUTHENTICATION_GUARD*` settings: the chart refuses to
render the guard without `sso.enabled`). Previews do not get it: they are not
behind authentik and keep Firefly's own login.

**Read `apps/firefly-iii/templates/sso.yaml` before touching this.** Firefly does
no validation at all of that header, so whoever can make it see an e-mail IS that
user. What keeps it honest: authentik's decision on every request except `/api`,
the gateway stripping client-sent `x-authentik-*` identity headers (gitops,
`services/platform/gateway/config`), and authentik's access policy (the
`firefly` application in the infra repo's `14-sso/managed`: `platform-admins`).

- The e-mail authentik knows MUST equal the existing Firefly account's, exactly
  (Postgres compares case-sensitively): otherwise a second, empty account is
  created. A new e-mail never becomes owner, only the first user ever created is.
- `/api` is not behind the forward-auth (mobile apps and the data importer use a
  Firefly personal access token), Firefly protects it with that token.
- "Logout" in Firefly only ends Firefly's own session; the next request signs
  back in. To really sign out, sign out of authentik.
- **Merge order**: needs authentik on the cluster, so merge after the
  IntegratedDynamic `gitops` and `infrastructure` authentik PRs. Without it the
  forward-auth has nothing to ask and Firefly answers 403 (it fails closed).

## Backup and restore (the real Firefly instance)

Firefly's data lives only on two volumes (the PostgreSQL data and the uploads), and
a cluster `down` deletes them. The platform snapshots both every 4 hours with Velero
(IntegratedDynamic/gitops, `velero` chart, schedule `firefly-data`, kept 60 days) and
the `firefly-restore` entry of `bootstrap/values.yaml`, the wave BEFORE Firefly,
brings the latest snapshot back on a fresh cluster. The restore is the gitops repo's
generic `charts/velero-pvc-restore` (`source: gitops`): one copy of the logic, shared
with authentik; its README explains what it checks and how to run a restore drill.

- A running cluster is a no-op: it never overwrites a volume that exists.
- It fails closed (only Firefly waits, nothing else on the platform) rather than
  starting Firefly on empty volumes when a backup should restore.
- Not backed up here, on purpose: `APP_KEY` and the DB password (OpenBao, whose own
  hourly snapshot carries them; the restored database needs them), the previews
  (their own `firefly-pr-<N>` namespaces, fresh data).
- A snapshot is crash-consistent and up to 4 hours old.
- Take one now: `kubectl exec -n velero deploy/velero -c velero -- /velero backup
  create --from-schedule velero-firefly-data --wait`.
- Merge order: the gitops chart must exist on gitops `main` first (the entry reads it
  from there), like the SSO.

## Preview environments (per pull request)

Label a PR with **`preview`** and an ApplicationSet
(`bootstrap/templates/previews.yaml`, Pull Request generator) spawns an
ephemeral Firefly III at `https://firefly-pr-<N>.staging.scalepack.fr`, in its
own namespace `firefly-pr-<N>` with its own empty PostgreSQL. Each push to the
PR re-renders it; closing/merging the PR (or removing the label) deletes the
Application, the namespace and the volumes.

- Detection is by polling (every 3 min), no webhook, no GitHub token (public
  repo: ~20 API calls/h against the 60/h anonymous limit). If that becomes
  limiting, add a token or a webhook.
- Opt-in by label on purpose: each preview costs a Firefly pod + a Postgres
  on a small cluster.

### Known shortcut: previews share the real credentials

Previews read the **same** OpenBao path as the real instance
(`apps/firefly-iii/firefly-credentials`: `APP_KEY` and DB password). The data is separate
(each preview has its own fresh database), but a preview can decrypt nothing
of prod's yet shares its secrets. Accepted for now; the fix is a dedicated
`apps/firefly-preview/credentials` (Terraform-managed in the infra repo) read
by the preview Applications only.
