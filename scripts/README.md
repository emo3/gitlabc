# Scripts

Small helpers for running a local GitLab installation on k3d. Run them from
the repository root, for example: `bash scripts/check_status.sh`.

| Script | Purpose |
| --- | --- |
| `backup_gitlab.sh` | Create a GitLab backup and copy it, with Rails secrets, to the host. |
| `check_latest_stable.sh` | Compare local version pins, including the sibling Runner chart pin when present, with current stable upstream releases. |
| `check_status.sh` | Wait for the GitLab Helm release and its workloads to be healthy; fail on a failed release and print diagnostics on timeout. |
| `configure_gitlab_lan_ip.sh` | Safely add the configured GitLab LAN address as a persistent NetworkManager secondary address. |
| `configure_gitlab_ssh_key.sh` | Add the local SSH public key to the local GitLab account. |
| `configure_k3d_registry_pull.sh` | Allow k3d nodes to pull from the local GitLab Container Registry. |
| `create_mkcert.sh` | Create and install a locally trusted TLS wildcard certificate for GitLab. |
| `docker_cleanup_safe.sh` | Prune only dangling images and build cache; can install a daily systemd timer. |
| `create_user.sh` | Create or reset a GitLab user without sending email. |
| `deploy_gitlab.sh` | Install or upgrade the GitLab Helm release. |
| `dev_dependencies.sh` | Set up or tear down GitLab's local supporting dependencies. |
| `import_github_project.sh` | Import a GitHub repository into a local GitLab group. |
| `migrate_registry_metadata_database.sh` | One-time migration of Registry metadata from object storage to PostgreSQL. |
| `reset_cluster.sh` | Remove GitLab and the entire k3d cluster; it may also prune Docker data. |
| `reset_local.sh` | Remove GitLab while keeping the k3d cluster. |
| `restore_gitlab.sh` | Restore a GitLab backup archive into the local deployment. |
| `start_gitlab.sh` | Reconcile prerequisites, deploy GitLab, and wait for it to become healthy. |
| `stop_gitlab.sh` | Stop the k3d cluster while retaining GitLab data. |
| `switch_gitlab_role.sh` | Safely promote `almalt` after fencing `almalinxo` and handing off the shared LAN endpoint. |
| `sync_backups.sh` | Pull `.backups/` from the primary (`.80`) or standby (`.141`) GitLab host. |

## Notes

- Use `bash scripts/<script>.sh -h` when a script supports help.
- Use `check_latest_stable.sh -a -r -H` to update drifting pins and rerun the
  relevant idempotent Ansible/deploy workflows. Its Ansible step does not create
  or start k3d; use `start_gitlab.sh` when cluster lifecycle management is wanted.
  Use `-s` without `-a` for an audit that requires manual review before changes.
  On the first apply, it copies the tracked defaults into ignored local files:
  `.tool-versions.local.yml`, `.gitlab-versions.local.env`, and the sibling
  `gitlabr/.runner-versions.local.env`. Subsequent checks, direct playbook runs,
  and deployments use these local pins. A fresh checkout uses the tracked
  defaults until its first apply; back up or copy the local files if the exact
  pins need to be retained or shared. Version-only updates need no Git commit.
  GitLab chart selection requires a dated, non-draft official release
  announcement. Runner selection requires a published GitLab Runner Release
  entry. A newer chart alone is insufficient, and unavailable announcement
  metadata stops the check. Automatic application downgrades are refused,
  including when the deployed version is newer than its configured pin.
- `check_status.sh`, `start_gitlab.sh`, `stop_gitlab.sh`, and the reset,
  deploy, certificate, and configuration helpers take their settings from
  environment variables rather than command-line arguments. `check_status.sh`
  requires the `RELEASE_NAME` Helm release (default `gitlab`) to be `deployed`;
  a failed or removed release exits immediately with diagnostics instead of
  waiting for the timeout.
- Take a backup before `reset_local.sh`, `reset_cluster.sh`, or the Registry metadata migration.
- `reset_cluster.sh` is destructive; with its default settings it also removes unused Docker resources.
- Run `bash scripts/docker_cleanup_safe.sh` once to install its idempotent daily per-user systemd timer. Later runs skip installation when that timer is enabled and active. The timer reclaims Docker space without deleting k3d/GitLab data and reports usage before and after cleanup.

## Common operations

```bash
# Back up (saves the archive and Rails secrets in .backups/)
bash scripts/backup_gitlab.sh

# List or restore backups; restoring overwrites current GitLab data
bash scripts/restore_gitlab.sh -l
bash scripts/restore_gitlab.sh

# Pull backup files from the primary or standby host (does not delete local files)
bash scripts/sync_backups.sh .80
bash scripts/sync_backups.sh .141

# Run safe Docker cleanup now (never removes containers, volumes, or networks)
DOCKER_CLEANUP_RUN=true bash scripts/docker_cleanup_safe.sh

# One-time Registry migration; do not push/delete images until it completes
REGISTRY_METADATA_MIGRATION_CONFIRM=true \
  bash scripts/migrate_registry_metadata_database.sh
```

Keep the backup archive and Rails secrets together; both are needed to restore.
After a successful host copy, the backup script keeps the three most recent
matching archives in object storage and on the host. Set `BACKUP_KEEP_COUNT`
to a positive integer to change this limit. Cleanup runs only when a backup is
created, and does not remove archives copied to another host by `sync_backups.sh`.
Use `TIMEOUT_SECONDS=<seconds>` to extend `check_status.sh` beyond its
720-second default.

## Stable LAN endpoint

Run GitLab on AlmaLinux with the configured `GITLAB_EXTERNAL_IP` as a
permanent secondary address on its NetworkManager connection. Reserve that
address in DHCP. This keeps the GitLab URL stable without a host-to-host VIP
handoff mechanism.

After reserving the address, run `bash scripts/configure_gitlab_lan_ip.sh`.
It detects the default-route device and its active NetworkManager connection,
checks the address is unused before first assignment, and is safe to rerun.
Set `GITLAB_LAN_DEVICE`, `GITLAB_LAN_CONNECTION`, or `GITLAB_LAN_PREFIX` when
the automatic choices are not appropriate.

Use `backup_gitlab.sh` and `restore_gitlab.sh` to recover GitLab on a separate
host; that recovery host uses its own LAN address.

## Primary/standby handoff

The configured `GITLAB_EXTERNAL_IP` is the shared GitLab endpoint. The
primary host is `almalinxo` (`192.168.86.80`) and the standby is `almalt`
(`192.168.86.141`). Both hosts must have the same GitLab repository and
`.gitlab.env`; add the role settings from `.gitlab.env.example` on both.

The helper auto-detects the host from its hostname (`almalinxo` or `almalt`)
or its management address (`192.168.86.80` or `192.168.86.141`) and records
the role SSH settings in `.gitlab.env`. Set up key-based SSH in both
directions and passwordless `sudo` for the NetworkManager/IP commands on both
machines. Run `promote` on either host to make that host active:

```bash
bash scripts/switch_gitlab_role.sh promote
```

It stops GitLab and removes the shared endpoint from the peer before claiming
that address and starting GitLab locally. It refuses to promote when it cannot
fence the peer, preventing split-brain. This is a manual failover; it does not
replicate GitLab data, so restore a recent backup before promoting if it is
not current.

Both actions are idempotent. If the local host already has the requested role
and its peer has the opposite role, the script makes no changes. Otherwise it
automatically repairs the two-host state; it never prompts for confirmation.

Run the script with no arguments to reconcile the configured default roles:
`almalinxo` is active and `almalt` is standby. Run it with `standby` to make
the current detected host standby. It immediately stops GitLab and releases
the shared endpoint:

```bash
bash scripts/switch_gitlab_role.sh standby
```

## Scheduled continuity backups

The `gitlab-continuity-backup.timer` user timer runs daily at 02:00 local
time on both machines, with up to five minutes of jitter. Only the host
holding 192.168.86.50 creates a backup. User lingering keeps the timer active
after logout; a powered-off machine cannot run a timer. Backups are saved in
`/mnt/O3T/code/gitlabc/.backups/continuity` on alo and
`/mnt/spare/code/gitlabc/.backups/continuity` on almalt. Each set contains an
archive, its Rails secrets, and SHA256SUMS. The peer copy is verified; failed
replication leaves the local set and is retried on the next backup run.

Inspect timer and the last service result with:

```bash
systemctl --user list-timers gitlab-continuity-backup.timer
systemctl --user status gitlab-continuity-backup.service
journalctl --user -u gitlab-continuity-backup.service --since '2 days ago'
```

This is a daily recovery-point target, not a guarantee: a failed backup or
an offline peer increases the potential loss. There is no configured remote
alerting or automatic retention yet; monitor failures and free disk space.
Copies on the NTFS mounts are readable to other local users. A checksum verifies
copy integrity, not restoreability; test restores and resolve the registry
metadata database and OpenBao warnings before relying on the backups as complete.
The two disks are at the same site, and almalt's spare partition shares its
system disk. An unreachable peer is not proof of fencing.
