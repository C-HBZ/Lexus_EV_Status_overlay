# Raspberry Pi maintenance automation reference

This note records the current app deployment details and the existing ClassCharts
updater pattern to support a future Pi-wide maintenance tool. It does not install
or schedule an updater.

## Existing ClassCharts pattern

The `home_notifiers/update_home_notifiers.sh` script in
[C-HBZ/ClassCharts](https://github.com/C-HBZ/ClassCharts) is run weekly by cron.
It downloads the notifier scripts, shared helper, requirements, and its own
updated copy from the repository's `main` branch, staging downloads in a
temporary directory before replacing installed files. The ClassCharts README
documents a Sunday 16:00 cron entry.

That updater is app-scoped: it does not update Raspberry Pi OS packages or
manage other applications. It deliberately leaves `notifier.env`, logs, cached
calendar data, and success markers untouched. The future maintenance tool can
reuse its simple self-update pattern while coordinating multiple app-specific
updaters.

## Lexus EV overlay deployment

Current installation details on the Pi:

| Item | Value |
| --- | --- |
| Repository | `C-HBZ/Lexus_EV_Status_overlay` |
| Installed script | `/home/pi/lexus_overlay.py` |
| systemd unit | `lexus-overlay.service` |
| Unit file | `/etc/systemd/system/lexus-overlay.service` |
| Service user | `pi` |
| Credentials | `/home/pi/.config/lexus-overlay/secrets.env` |

The secrets file is outside the repository, must remain owned by `pi`, and must
have mode `600`. The app reads it directly; it is not a systemd `EnvironmentFile`.
Updates must never replace it, print its contents, or put it in logs or backups
that are readable by other users.

The current Pi runs Raspberry Pi OS 11 (Bullseye) with Python 3.9. Its installed
PyToyoda 4.3.0 package has a local compatibility patch for Toyota's current API
headers (`CLIENT_VERSION = "2.26.1"` and `x-osname: Android`). That modification
is in Python's user site-packages, not in this repository. A future dependency
or OS upgrade must account for it; blindly reinstalling/upgrading PyToyoda may
remove the patch. Validate the API and overlay after any dependency change.

The systemd unit requires the graphical session settings (`DISPLAY=:0` and
`XAUTHORITY=/home/pi/.Xauthority`). A successful app update should restart
`lexus-overlay.service` and verify that it remains active.

## Requirements for a future Pi-wide updater

- Keep an explicit per-app manifest: source repository/files, installed paths,
  protected configuration paths, validation checks, and service restart/health
  checks.
- Use bounded network retries and timeouts. Download and validate all files for
  an app before replacing its live files; retain a rollback copy if validation
  or service health checks fail.
- Never overwrite credentials, environment files, logs, caches, runtime state,
  or user-maintained systemd configuration.
- Log update start, source revision, changed apps, validation/restart results,
  and errors without logging secrets.
- Treat application updates and operating-system package updates as separate
  operations. Do not combine unattended full OS upgrades with app pulls until
  the maintenance window, reboot policy, rollback approach, and alerting have
  been agreed.
- Decide the central schedule later. The ClassCharts Sunday 16:00 cron entry is
  only its current app schedule, not an agreed schedule for all Pi maintenance.
