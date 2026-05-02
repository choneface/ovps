---
name: ovps
description: Use the `ovps` CLI to read, write, and execute against a remote VPS that runs openclaw — push/pull files, exec on host or inside the container, query the openclaw SQLite dbs, deploy skills, tail logs. Reach for this whenever the user references "the VPS", "openclaw", an `oc:` path, or wants to inspect a remote agent's workspace.
---

# ovps — remote VPS / openclaw helper

`ovps` is a thin bash wrapper around `ssh`, `rsync`, `docker exec`, and an in-container `python3 sqlite3` query helper. It is the cheap-context way to work with a remote VPS — no need to mirror the whole filesystem locally or hold an ssh session open in the editor.

## Before using

Run `ovps config` to confirm it's set up. If it errors with `OVPS_HOST not set`, the user needs to copy `.env.example` to `.env` and fill it in. Don't try to fix this for them silently.

If `ovps` isn't on `PATH`, the user needs to symlink it into a PATH dir (`ln -s "$REPO/ovps" ~/.local/bin/ovps`) or add the repo dir to PATH.

## Command reference

```
ovps push <local> <remote>             rsync local → VPS
ovps pull <remote> <local>             rsync VPS → local
ovps sync [subpath]                    mirror oc:[subpath] → $OVPS_SNAPSHOT_DIR
ovps exec <cmd...>                     run on the VPS host
ovps oc   <cmd...>                     run inside the openclaw container
ovps cat  <oc-path>                    print a remote file
ovps ls   <oc-path>                    list a remote directory
ovps logs [-f] [container]             docker logs (default: openclaw)
ovps db   <oc-db-path> "<sql>"         query a sqlite db (json out)
ovps skill push <dir> [--agent <id>]   deploy a skill globally or to one agent
ovps shell                             interactive ssh
ovps config                            print resolved config (creds masked)
```

## The `oc:` path prefix

Any remote path argument may start with `oc:`. It expands to `$OVPS_OC_DATA` (the openclaw data root on the host) for `push`/`pull`/`sync`/`cat`/`ls`/`exec`, and to `$OVPS_OC_DATA_IN_CONTAINER` (the in-container mount point) for `oc` and `db`.

```sh
ovps cat oc:workspace-weekendercrix/USER.md
ovps db  oc:workspace-weekendercrix/data/newsletters.db "select * from emails limit 5"
ovps push ./my-skill oc:skills/my-skill
```

Expansion only fires when the *whole arg* starts with `oc:`. Inside an arbitrary shell command (`ovps exec` or `ovps oc`), `oc:` embedded in the middle of a string is left alone — write the absolute path explicitly.

## Recipes

**Read an agent's identity / soul / memory:**
```sh
ovps cat oc:workspace-weekendercrix/SOUL.md
ovps ls  oc:workspace-weekendercrix/memory
```

**Mirror a workspace locally for fast browsing:**
```sh
ovps sync workspace-weekendercrix
# files appear under $OVPS_SNAPSHOT_DIR/workspace-weekendercrix/
```

**Tail openclaw logs:**
```sh
ovps logs -f
```

**Deploy a skill you wrote locally:**
```sh
ovps skill push ./my-skill                    # global, available to every agent
ovps skill push ./my-skill --agent coachcrix  # only coachcrix sees it
```

**Query a sqlite db inside the container:**
```sh
ovps db oc:workspace-weekendercrix/data/newsletters.db \
  "select date, subject from emails order by date desc limit 10"
```
Output is JSON (one row per object). For writes, you get `{"rowcount": N}`.

**Run something inside the container:**
```sh
ovps oc 'ls /data/.openclaw/skills'
ovps oc 'cd /data/.openclaw && du -sh workspace-*'
```

**One-off shell on the VPS:**
```sh
ovps shell
```

## Conventions to follow

- **Don't mirror the entire openclaw tree** unless the user asks. `ovps sync` with no args pulls *everything* and can be large. Prefer `ovps cat` / `ovps ls` for one-off lookups, `ovps sync <subpath>` when you need a working copy.
- **Per-agent data goes in `workspace-<agent>/`.** Don't drop agent-specific files in the global root.
- **SQLite dbs live in the container.** Use `ovps db` (which goes through `docker exec python3`) rather than copying the db locally — the file may be open by the agent process.
- **Skills are directories.** Each skill is a directory containing at minimum a `SKILL.md`. `ovps skill push` rsyncs the whole directory.

## Failure modes

- `OVPS_HOST not set` → user needs to set up `.env`.
- `sshpass required for password auth` → tell the user to either install sshpass or (preferred) switch to `OVPS_KEY=~/.ssh/id_...`.
- `Permission denied (publickey)` after switching to keys → the public key isn't on the VPS yet. Append it: `ssh-copy-id -i ~/.ssh/id_ed25519.pub user@host` (or the manual `cat | ssh ... 'cat >> ~/.ssh/authorized_keys'` equivalent).
- `ovps sync: remote not found` → the path under `oc:` doesn't exist; `ovps ls oc:` to see what is there.
- `cat: ...: No such file or directory` (from `ovps db`) → the path is wrong *as seen inside the container*. Check `OVPS_OC_DATA_IN_CONTAINER`.
