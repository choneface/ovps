# ovps

A small bash CLI for working with a remote VPS that runs [openclaw](https://github.com/hostinger/hvps-openclaw).
Wraps `ssh`, `rsync`, `docker exec`, and an in-container `sqlite3` query helper so you can push files, run commands, tail logs, and read agent state without keeping a heavy SSH session in your editor's context.

It is generic — point it at any VPS via `.env`. The openclaw shortcuts are configurable.

## Install

```sh
git clone https://github.com/<you>/ovps ~/code/ovps
cd ~/code/ovps
cp .env.example .env
$EDITOR .env
ln -s "$PWD/ovps" /usr/local/bin/ovps   # or add this dir to PATH
```

If you authenticate with a password (not recommended; prefer SSH keys), install `sshpass`:

```sh
brew install sshpass     # macOS
apt-get install sshpass  # Debian/Ubuntu
```

## Configure

Edit `.env`:

```sh
OVPS_HOST=1.2.3.4
OVPS_USER=root
OVPS_KEY=~/.ssh/id_ed25519        # OR set OVPS_PASSWORD instead
OVPS_OC_DATA=/docker/openclaw-874u/data/.openclaw
OVPS_OC_CONTAINER=openclaw-874u-openclaw-1
OVPS_SNAPSHOT_DIR=$HOME/Desktop/repos/openclaw-context/files
```

`.env` is gitignored; never commit it.

## Commands

```
ovps push <local> <remote>       rsync local → VPS
ovps pull <remote> <local>       rsync VPS → local
ovps sync [subpath]              mirror oc:[subpath] into $OVPS_SNAPSHOT_DIR
ovps exec <cmd...>               run on the VPS host
ovps oc   <cmd...>               run inside the openclaw container
ovps cat  <oc-path>              print a remote file
ovps ls   <oc-path>              list a remote directory
ovps logs [-f] [container]       docker logs (default: openclaw container)
ovps db <oc-db-path> "<sql>"     query a sqlite db (json out)
ovps skill push <dir> [--agent <id>]   deploy a skill globally or to one agent
ovps shell                       interactive ssh
ovps config                      print resolved config (creds masked)
```

### `oc:` path prefix

Any command that takes a remote path accepts an `oc:` prefix that expands to `$OVPS_OC_DATA`. Inside `ovps oc` and `ovps db` it expands to the in-container mount (`$OVPS_OC_DATA_IN_CONTAINER`). Examples:

```sh
ovps cat oc:workspace-weekendercrix/USER.md
ovps ls  oc:workspace-weekendercrix/skills
ovps push ./newsletters oc:workspace-weekendercrix/data
ovps db   oc:workspace-weekendercrix/data/newsletters.db "select count(*) from emails"
```

## Security notes

- Prefer SSH keys over passwords. Rotate any password that has touched a chat log.
- `.env` is gitignored. Don't override that.
- `ovps` uses `accept-new` host key checking, which trusts the host on first connect. If you want stricter behavior, set `OVPS_HOST` after pre-populating `~/.ssh/known_hosts`.

## Why bash

Every command is one obvious shell line: `ssh`, `rsync`, `docker exec`. No package manager, no runtime, no version drift. If you need structured logic on top, layer Python on top — `ovps db` already does this internally for SQLite.
