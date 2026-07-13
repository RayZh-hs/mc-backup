# mc-backup design

## Goal

Run a tiny HTTP service on the Minecraft host that owns the Minecraft server
process and exposes token-protected curl endpoints for backups, restores, and
server lifecycle commands.

The service is intentionally dependency-free: Python 3 standard library only.

## Project structure

```text
mcbackupd.py              # service entrypoint and implementation
config.example.json       # copy to config.json and edit tokens/paths
docs/api.md               # minimal HTTP API
docs/usage.md             # install and operation guide
systemd/mcbackupd.service # optional systemd unit template
tests/test_mcbackupd.py   # unit tests for core behavior
```

## Runtime model

- `mcbackupd.py CONFIG` starts an HTTP server and keeps one Minecraft child
  process in memory.
- Start/stop/restart commands operate only on that child process. The service
  does not attach to unrelated Minecraft processes already running outside it.
- On shutdown, the service sends `stop` to the child process and waits before
  terminating it.
- The default server directory is `/srv/minecraft`; override it in
  `config.json` for your host layout.
- `world_dir` and `backups_dir` may be absolute or relative to `server_dir`.
- If `server_command` is omitted, the service uses:

  ```text
  java -jar <detected jar> nogui
  ```

  It prefers `server.jar`; otherwise it accepts exactly one `*.jar` in
  `server_dir`.

## Backup model

- Backups are stored as directories under `[server_dir]/backups/[name]`.
- Backup names are generated as local time `YYYYmmdd-HHMMSS` unless `n`/`name`
  is provided.
- Names are restricted to `A-Z`, `a-z`, `0-9`, `.`, `_`, and `-`, length
  `1..64`; slashes and traversal are rejected.
- The backup directory contains only the copied world data.
- Backup metadata is stored separately in
  `[server_dir]/backups/.mcbackup-index.json` so restoring a backup cannot copy
  service metadata into the Minecraft world.
- While the Minecraft child process is running, backup creation sends
  `save-off`, `save-all flush`, copies the world, then sends `save-on`.
- Backup, restore, delete, and lifecycle operations are serialized with one
  process lock.

## Restore model

- `POST /r/<name>` restores a backup by stopping the Minecraft child process,
  replacing `world_dir`, and starting the server again by default.
- `restart=0` leaves the server stopped after the restore.
- Restore uses a temporary move of the current world so a failed copy can roll
  back the old world.

## Auth and responses

- Tokens are configured as `{ "username": "token" }`.
- A token may be passed as `?t=...`, `?token=...`, or
  `Authorization: Bearer ...`.
- Responses are JSON. Success always includes `"ok": true`; failures include
  `"ok": false` and `"error"`.
