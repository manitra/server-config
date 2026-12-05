# server-config - my ansible playground :)

The entry point is `daily.yml` which is supposed to be called ... daily.
(Thank you Mr Obvious!)

## Collections

Install the required Ansible collections before running the playbooks:

- `ansible-galaxy collection install -r collections/requirements.yml`

## Package updates and Ubuntu phasing

`roles/maintain` runs `apt` with `upgrade: dist` on every host, every night.

Ubuntu stages part of its `-updates` pocket as **phased updates**: only a
percentage of machines see each update as installable at a time, so
`apt-get dist-upgrade` reports some packages as *deferred due to phasing* and
leaves them at the old version. `apt list --upgradable` ignores phasing, so
Coolify's weekly patch check lists those same packages as pending and emails
about them even though the nightly run already did everything it was allowed to.

This role opts the fleet out of phasing by default
(`maintain_apt_include_phased_updates: true` in
`roles/maintain/defaults/main.yml`), by writing
`/etc/apt/apt.conf.d/99-phased-updates`:

```
APT::Get::Always-Include-Phased-Updates "true";
```

Set the variable to `false` to restore Ubuntu's staged rollout, so updates apply
only once this host is reached by the phasing percentage.

To re-apply only that setting: `ansible-playbook daily.yml --tags apt_phasing`.

## vps12 SMTP relay

`vps12.manitra.net` is also in the `smtp_relay` group. Relay accounts are defined in `group_vars/smtp_relay.yml` under `relay_users`; each user has its own vaulted password, allowed sender regex, and allowed client IP list.

Before applying `daily.yml`, make sure every relay user password referenced from `group_vars/smtp_relay.yml` exists in `group_vars/all/vault.yml`, under `smtp_relay.users`. The role fails safely when a relay password is empty or missing.

## Coolify ownership and Traefik access logging

Coolify owns `/data/coolify/proxy/docker-compose.yml`: it is rendered from
Coolify's database and replaced on every proxy update. **Never edit it from
Ansible** - the change is lost on the next render.

The `coolify-auth` fail2ban jail needs Traefik access logging, so the role:

1. Writes `/data/coolify/proxy/docker-compose.ansible.yml`, a Compose override
   that replaces Traefik's command with the same command Coolify uses **plus**
   `--accesslog`, `--accesslog.filepath=/traefik/access.log` and
   `--accesslog.format=json`. Nothing else is changed.
2. Sets `COMPOSE_FILE=/data/coolify/proxy/docker-compose.yml:/data/coolify/proxy/docker-compose.ansible.yml`
   on the `coolify-proxy` container. Compose picks up every mounted compose file
   automatically, so Coolify's own `docker compose up` and its restarts merge
   the override. The override is also read back as a bind mount on restart, so
   it reaches the container on the next proxy restart.
3. Rotates the access log with logrotate (`copytruncate`, daily or at 200M,
   14 files kept). Before this the log grew to ~6 GB and was copied into every
   restic snapshot.

If access logging is ever disabled (`coolify_fail2ban_enabled: false`), the
override and the logrotate rule are removed again.

Once Coolify's `latest` image changes its default Traefik command, update the
override to match. The role warns when Traefik runs without `--accesslog`.

## Jenkins and the nightly play

`vps12` runs Jenkins, and the nightly `daily.yml` play is one of its builds. A
package upgrade normally restarts Jenkins from the deb postinst, which kills the
running play. The `maintain` role installs `/usr/sbin/policy-rc.d` so `dpkg`
never restarts or stops `jenkins`, and the `jenkins` role installs a
`jenkins.service.d/restart.conf` drop-in that restarts Jenkins once a day at
06:30, well after the 03:00 play.

The daily job runs over SSH from `vps12` (the `server-config` Jenkins job passes
`--vault-password-file`), using the existing SSH access it already has to every
host.

## Coolify restic backup

The `coolify` role's backup tasks run on every host of the `[coolify_workloads]`
inventory group, i.e. the Coolify platform (`[coolify]`) **and** its registered
workers (`[coolify_worker]`). Each host backs up its own local Docker workloads.

### How it works

1. A wrapper script (`/usr/local/sbin/coolify-backup`) is deployed to the host.
2. At the scheduled time the script:
   - Auto-discovers all running Postgres/MySQL/MariaDB containers and runs
     logical dumps **inside** them (using `mariadb-dump` on MariaDB images and
     `mysqldump` elsewhere).
   - Auto-discovers mounted Docker host paths from running containers.
   - Backs up the resolved paths with `restic`, **excluding** raw DB data
     directories, which are unsafe for live file snapshots.
   - Prunes old snapshots (daily/weekly/monthly retention).
   - Removes the generated dumps after they are safely stored in restic.
   - A single failed dump no longer aborts the run: the failure is logged and
     the script exits non-zero after the backups it could still perform.
3. The restic repositories live on `vps06` under
  `/home/backuper/backup/<host>/`, accessed over SFTP as `backuper`.
  - `restic-coolify` stores the host's Coolify platform data.
  - `restic-<public-domain>` stores each discovered Coolify application project.
4. The role now bootstraps the source host SSH key, trusts `vps06`, creates the
   destination directory on `vps06`, and authorizes the source host key there.
5. The `backuper` account on `vps06` is managed through the `maintain` role, so
   the backup destination is codified in the repo too.
6. The Traefik runtime files are **not** backed up: the (rotated) access log and
   `acme.json` are excluded, and a one-time snapshot rewrite
   (`coolify_restic_stale_paths`) drops the blobs older snapshots captured.

### Why this is the safe default

- **Do not** rely on live file-level copies of running Postgres/MySQL volumes.
- Back up databases with **logical dumps** from inside their containers.
- Back up upload/document/application files and Docker volumes with `restic`.
- Auto-discovery means new Coolify apps are covered without editing host vars.
- Exclude extra paths only when you intentionally want to skip them.

### Shared Coolify backup configuration

- `group_vars/coolify_workloads/main.yml` enables backup by default for the whole
  `[coolify_workloads]` group (platform + workers).
- `group_vars/coolify/main.yml` enables automatic localhost SSH bootstrap for
  Coolify and keeps primary-user key management non-exclusive on those hosts so
  the generated Coolify key is not stripped by the `maintain` role.
- `group_vars/coolify_workloads/vault.yml` is a **whole-file vault**, so
  `ansible-vault edit group_vars/coolify_workloads/vault.yml` works normally.
- `group_vars/coolify_workloads/vault.example.yml` shows the plaintext
  structure, including where `coolify_restic_recovery_password` is stored.
- The repository base path is derived automatically as:
  `sftp:backuper@vps06.manitra.net:/home/backuper/backup/<inventory-short-host>`
- Each backup run creates or updates one repo per project, for example
  `restic-coolify`, `restic-sign.mg`, or `restic-mission.eto.mg`.
- Recovery-key management is enabled for the whole group.

### Manual overrides when autodiscovery is not enough

You can still add manual exceptions in `host_vars/<host>/main.yml`:

```yaml
coolify_backup_database_dumps_extra:
  - name: app1-postgres
    type: postgres
    container_name_prefix: "app1-postgres-"
    user: postgres
    password_env: POSTGRES_PASSWORD
    output: "{{ coolify_backup_generated_dir }}/app1-postgres.sql.gz"

coolify_restic_excludes:
  - "{{ coolify_base_dir }}/databases"
  - /var/lib/docker/volumes/app1-cache/_data
```

### Adding another Coolify host

See the *How to onboard another Coolify host* section at the top of
`roles/coolify/tasks/backup.yml` for the full checklist. The short version:
- Add the host to `[coolify]` (platform) or `[coolify_worker]` (worker) in
  `inventory.ini`; both are children of `[coolify_workloads]`.
- Run `daily.yml` (or `daily.yml --tags coolify_backup` to only run backups).
- Only add `host_vars/<host>/main.yml` if that host needs exceptions such as
  manual dump overrides or extra excludes.
