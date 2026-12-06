# Yocto-builder

Yocto/OpenEmbedded build environment with kas, published to GHCR.

## Tags

| Tag | Base |
|---|---|
| `ubuntu-18.04` | Ubuntu 18.04 (kas 2.6.3, Python 2.7 for pre-dunfell) |
| `ubuntu-20.04` | Ubuntu 20.04 |
| `ubuntu-22.04`, `latest` | Ubuntu 22.04 (`latest` follows `DEFAULT_UBUNTU`) |
| `ubuntu-24.04` | Ubuntu 24.04 |
| `ubuntu-26.04` | Ubuntu 26.04 |

`linux/amd64` only; Linux hosts only.

## Quick start

    ./yocto-shell                          # 22.04, cwd mounted at /workdir
    ./yocto-shell -u 24.04
    ./yocto-shell -w ~/projects/bsp

The container runs as your host uid/gid (the `yocto` user is remapped at
startup), so files in `/workdir` stay owned by you. Run `kas build` etc.
from the shell.

The image is pulled on every run so you always get the latest build. Use
`-n` (or `YOCTO_PULL=missing`) to skip that, e.g. when offline.

`-b` builds the image from this checkout's `Dockerfile` (tagged
`yocto-builder:local-ubuntu-<version>`) and uses it instead of pulling, to
try Dockerfile changes without waiting for CI.

Downloads and sstate persist in `~/.yocto-cache` across runs. Override with
`-c DIR` or `YOCTO_CACHE`. To reuse a project's existing `build/downloads`
and `sstate-cache` instead (shared with builds you run on the host), use
`-l`.

## More docker options

    ./yocto-shell -v /srv/nfs:/deploy        # extra bind mount (repeatable)
    ./yocto-shell -e MACHINE=imx8mp-evk      # extra env var (repeatable)
    ./yocto-shell -E build.env               # env vars from a file
    ./yocto-shell -C 8                       # limit to 8 cores

Hardware access, for flashing, a serial console or `runqemu` tap networking
(normal builds need neither):

    ./yocto-shell -D /dev/ttyUSB0            # one device (repeatable)
    ./yocto-shell -P                         # privileged, all of /dev

With `-D`, the container user joins the device's group, so no `sudo` is
needed. `-P` gives the container full access to the host and every device,
including ones plugged in later; the user gets your host groups (e.g.
`uucp`/`dialout`, `disk`), so access matches the host.

On Docker older than 20.10.10 (e.g. Ubuntu 20.04's `docker.io`), images
22.04 and newer run with `--security-opt seccomp=unconfined`: that Docker's
seccomp profile blocks the `clone3` syscall newer glibc uses, which makes
tools fail with "Operation not permitted". Upgrading Docker avoids this.

## Tools

Besides the Yocto host packages and kas, the image has `repo` (for BSPs
checked out from a repo manifest), `git-lfs` and `curl`.

## User

The container user is `yocto`, password `ubuntu` (passwordless `sudo` is
also enabled). Override at build time with `--build-arg PASSWORD=...`.

Commits made in the container use your host `git config --global`
`user.name`/`user.email` (fallback: `kas <kas@container>`).

The exact Python packages installed alongside kas are listed in
`/usr/share/doc/kas/pip-freeze.txt` inside the image.

## SSH fetches

A running ssh-agent is found and forwarded automatically, even under
`sudo`: `$SSH_AUTH_SOCK`, the systemd user agent (`ssh-agent.socket`),
`~/.ssh/agent/` (OpenSSH 10.1+), and GNOME/KDE/gpg-agent sockets are tried,
preferring one that holds keys.

What else is shared is set with `-s` (or `YOCTO_SSH`):

| Mode | Mounted read-only at `/home/yocto/.ssh` |
|---|---|
| `auto` (default) | If the agent holds keys: only `config`, `config.d`, `known_hosts` and `*.pub`, so private key files stay on the host. Otherwise all of `~/.ssh`. |
| `keys` | All of `~/.ssh`, e.g. when a host needs a key that isn't loaded in the agent. |
| `none` | Nothing, and no agent. |

An agent is needed for passphrase-protected keys.

bitbake fetches can't answer ssh's "trust this host?" prompt, so a host
missing from `known_hosts` fails with `Host key verification failed`. The
image ships pinned host keys for `github.com`, `gitlab.com`, `bitbucket.org`
and `ssh.bitbucket.org` in `/etc/ssh/ssh_known_hosts` (see `ssh_known_hosts`;
update it when a provider rotates keys). For other hosts, connect once on the
host (`ssh git@host`) and accept the key.

Check everything before a long build:

    ./yocto-shell -w ~/projects/bsp -k

This lists the forwarded agent's keys and tries a non-interactive ssh login
to every host used by `protocol=ssh` / `ssh://` URLs in the work dir's
recipes, reporting untrusted host keys, rejected keys and unreachable
hosts. Override the host list with `YOCTO_CHECK_HOSTS="git@host ..."`.

## Behind a proxy

Set `http_proxy` / `https_proxy` / `no_proxy` in your shell; `yocto-shell`
forwards them and lists them in `BB_ENV_PASSTHROUGH_ADDITIONS` so bitbake
doesn't strip them.

Pre-kirkstone releases use the old name; run
`export BB_ENV_EXTRAWHITE="$BB_ENV_PASSTHROUGH_ADDITIONS"` in the shell first
(kas handles this itself). Don't set it for kirkstone or newer: bitbake
rejects it.

## Using the cache mounts

`yocto-shell` exports `DL_DIR=/downloads` and `SSTATE_DIR=/sstate` and adds
them to the bitbake passthrough list, so the defaults in `bitbake.conf`
(`DL_DIR ?= ...`) pick them up. kas forwards both variables on its own. No
`local.conf` changes are needed, unless it hard-assigns them with `=`; in
that case change those lines to `?=` or remove them.

## Bumping versions

Edit `versions.env`. The build matrix and the default for `yocto-shell` both
read from it.

## CI

`build-image` builds every Ubuntu version on push, pull request, and weekly.
Each image is tested before it is pushed: a smoke test (kas on PATH, non-root,
locale, writable workdir, GNU coreutils, repo/git-lfs/curl, pinned ssh host
keys) and a uid-remap test. Pull requests build and test but don't push.

Actions are pinned to commit hashes (a tag can be moved to other code, a
hash can't); Dependabot opens weekly PRs to bump them.
