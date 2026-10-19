# The hiddenforge CLI

`hiddenforge` is the operator tool that ships with 2.1.0. It writes a compose fragment for you, prints your `.onion`, reports whether the service is reachable, audits the running container's hardening, and handles key backups. The same file is also built into the image, so most of it runs with `docker run` too.

## Install

The CLI is one file, `scripts/hiddenforge` in the repository. It needs Python 3.10 or later and uses only the standard library, so there is nothing to `pip install`. Install it where `sudo` also finds it, because `backup` needs root under Docker:

```bash
sudo install -m 0755 scripts/hiddenforge /usr/local/bin/hiddenforge
```

On an older Python it refuses to start and says so, instead of crashing half-way through a command:

```
hiddenforge needs Python 3.10 or later; this is Python 3.9.
```

2.0.4 has no CLI. On a 2.0.4 image, `docker run <image> version --json` just starts Tor.

## The 14 subcommands

Every subcommand accepts `--json`. The list below is the `commands` array in `manifest.json`, and a test keeps it equal to what the parser registers.

| Command | What it does | Key flags (defaults in brackets) |
|---|---|---|
| `setup` | Writes a compose fragment and a deploy script. Touches none of your files. | `--backend host:port`, `--name` [`myapp`], `--out` / `-o` [`./hiddenforge-deploy`], `--onion-port` [`80`], `--service` / `--services` (multi-service), `--image`, `--keys` [`./tor-keys`], `--container` [`tor`], `--runtime docker\|podman` [`docker`], `--force`, `--non-interactive` |
| `info` | Prints the machine contract (`manifest.json`). | `--json` |
| `version` | Prints name, version and contract version. | `--json` |
| `show` | Prints the `.onion` address(es). | `--keys`, `--name`, `--container` (asks the container, as the tor user, for an address the host cannot read) |
| `status` | Reports container, Tor and hidden-service readiness. | `--container` [`tor`], `--keys` |
| `doctor` | Checks the hardening of the running container. | `--container` [`tor`], `--keys`, `--keys-only` (skip `docker inspect`, check key files only) |
| `vanity` | Brute-forces a vanity `.onion` prefix with the generator inside the image. | `--prefix` (required), `--name` [`myapp`], `--keys`, `--threads` [`0`], `--bench`, `--seconds` [`5`], `--force`, `--image` |
| `backup` | Encrypted offline backup of the key volume. | `--keys`, `--out` (required), `--tool age\|gpg\|openssl`, `--passphrase-file`, `--require-aead` |
| `restore` | Restores a backup. | `--keys`, `--input` (required), `--tool`, `--passphrase-file`, `--force` |
| `rotate` | Destructive: archives the identity and starts over. | `--keys`, `--confirm` (must be the literal `ROTATE`) |
| `encrypt-key` | Encrypts one service's key directory at rest (offline). | `--keys`, `--name` (required), `--tool age\|gpg`, `--passphrase-file`, `--delete-plaintext`, `--force`, `--require-aead` |
| `decrypt-key` | Restores a key directory from its archive. | same flags as `encrypt-key` |
| `verify-image` | Verifies the signed image digest. | positional `image`, `--sigdir` [`signatures`], `--identity` [`sam@sambent.com`], `--skip-registry`, `--allow-classical-only`, `--allow-pq-only`, `--allowed-signers`, `--mldsa-pub` |
| `sbom` | Generates an SPDX SBOM for an image. | `--image`, `--out` [`./hiddenforge.spdx.json`], `--syft-image` |

Some flag notes that the table cannot hold:

- For `--tool`, `age` works only from an interactive terminal. `gpg` is the scriptable choice, through `--passphrase-file`. `openssl` is refused for `backup` because it is unauthenticated.
- `--require-aead` makes `backup`, `encrypt-key` and `decrypt-key` refuse an envelope that is CFB with MDC instead of authenticated encryption.
- `sbom` runs on the host. It drives a digest-pinned syft container through the Docker socket, which the HiddenForge image deliberately does not have.
- `verify-image` checks against pinned keys, never against keys found beside the signatures. It refuses when either half of the hybrid signature is missing; `--allow-classical-only` accepts a missing ML-DSA half and `--allow-pq-only` a missing SSH-FIDO2 half, both reported as `complete: false`, and an image with neither signature verified is refused even with both. See [Verifying the Image](Verifying-the-Image).

A typical first run:

```bash
hiddenforge setup --backend web:80 --name myapp --out ./deploy
docker compose -f compose.yml -f ./deploy/compose.service.yml up -d
hiddenforge show --keys ./tor-keys --name myapp --json
```

## The `--json` contract

With `--json`, stdout carries exactly one JSON document and nothing else. Any narration goes to stderr, so `hiddenforge show --json | jq .` is always safe.

| Rule | Detail |
|---|---|
| One document | A single line of JSON, keys sorted. |
| Always present | `ok` (true only when the exit code is 0) and `exit_code`. |
| Nulls kept | A field with no value is `null`, not omitted. A script polling for an address can tell "no address yet" (`onion: null`) from "field missing". |
| Errors | A failure puts the reason in an `error` field and still exits non-zero. |
| No prompts off a TTY | A command that would prompt exits 130 with an "aborted at prompt (no TTY)" error instead of hanging. |

To poll, call `hiddenforge status --json` and publish nothing until `ready` is true. Then read the address with `hiddenforge show --json`. This is the pattern `manifest.json` documents.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Refused or failed (see stderr, or the `error` field with `--json`) |
| 2 | Usage, validation or environment error |
| 3 | A key appeared at the output path while a `vanity` search was running |
| 4 | Not ready yet (`status`: the hidden service is not published; `show`: no address published yet) |
| 130 | Aborted at a prompt |

`doctor` exits 1 when any check fails and 0 otherwise. Warnings do not change the exit code.

## Which subcommands run inside the image

`docker run --rm <image> <cmd>` runs 11 of the 14. Anything else in that position boots Tor as usual.

```bash
docker run --rm sambent.dev/sam/hiddenforge:latest version --json
docker run --rm sambent.dev/sam/hiddenforge:latest info --json
```

| Runs in the image | Does not |
|---|---|
| `setup`, `show`, `doctor`, `version`, `info`, `vanity`, `encrypt-key`, `decrypt-key`, `backup`, `restore`, `rotate` | `status`, `verify-image`, `sbom` |

How the dispatch behaves:

- `show` and `doctor` run as the `tor` user through `su-exec`, because they read the 0700 tor-owned key directories, which root cannot traverse under rootless Podman. The other commands run as root so they can write into a host-owned key mount.
- `doctor` inside the image always adds `--keys-only`. There is no engine socket in the container, so it checks on-disk key hygiene only. The full hardening audit needs the host CLI.
- `vanity` runs the vendored generator (`vanity.py`) directly.
- The image sets `HIDDENFORGE_KEYS_DIR=/var/lib/tor/hidden_service`, so the key-volume default points at the mount.
- `age` and `gpg` are not in the image. `backup` and `encrypt-key` need them, so run those on the host.

## Environment variables

| Variable | Effect | Default |
|---|---|---|
| `HIDDENFORGE_ENGINE` | Container engine for every inspect, exec and run. Accepts `docker` or `podman`. | `docker` if it is on `PATH`, otherwise `podman` |
| `HIDDENFORGE_IMAGE` | Image used by `setup`, `vanity` and similar. | `sambent.dev/sam/hiddenforge:latest` |
| `HIDDENFORGE_KEYS_DIR` | Default for every `--keys` flag. | `./tor-keys` |

## What `doctor` checks

`doctor` reads the container's real state (its cgroup and capability set where it can) instead of trusting the compose file. Its checks cover capabilities, `no-new-privileges`, the read-only root, the seccomp profile (a container that still sets `seccomp=unconfined` fails), the process cap, swap, published ports, the log driver, DNS, the generated torrc and key-file modes. See [Security Model](Security-Model) for why each setting exists.

Two behaviours are new in 2.1.0 and affect how your deployment is judged.

**Restart policy, including systemd.** A container with no engine restart policy normally fails the restart check. If Podman labels the container with `PODMAN_SYSTEMD_UNIT`, meaning a systemd unit runs it, `doctor` checks the unit instead:

| Check | Pass condition | Severity |
|---|---|---|
| Unit restarts the container | The unit has `Restart=always` | fail |
| Container returns after a reboot | The unit's file state is `enabled` | warn |
| User services run without a login session | linger is on (checked when the engine is Podman) | warn |

The unit is read with `systemctl --user show`, then without `--user`. If it cannot be read, the check fails and names the unit.

**Host-network containers and DNS.** A container on the host network uses the host's resolver and cannot be given `dns:`. So `doctor` checks something else: whether any backend in `*_TOR_SERVICE_HOSTS` is a hostname. A hostname raises a warning that lists the names, and the fix is to give those backends as an IP or `localhost`, which are never looked up and pass. Outside host networking, the check wants `dns:` set to a loopback address.

For the Podman-specific checks (capabilities, linger, `podman-restart.service`), see [Rootless Podman](Rootless-Podman).

<!-- sources: Python>=3.10 guard -> scripts/hiddenforge:51-53; install cmd + stdlib only -> README.md:73-76; 2.0.4 no CLI -> README.md:161; 14 commands -> manifest.json:12-27; flags/defaults -> scripts/hiddenforge:3243-3372; help text for --tool/--require-aead -> scripts/hiddenforge:3308-3313,3339-3346; openssl refused -> scripts/hiddenforge:3308-3310; sbom host-only/syft -> README.md:291-293; verify-image pinned keys -> README.md:280-284; setup example -> README.md:62-71; --json stdout/stderr -> scripts/hiddenforge:186-191,3228-3230; one doc, ok/exit_code, nulls kept -> scripts/hiddenforge:174-183; sort_keys -> :182; error field -> README.md:481-483, scripts/hiddenforge:2007; no prompts off TTY -> README.md:80-81, scripts/hiddenforge:2003; poll pattern -> manifest.json:64; exit codes -> scripts/hiddenforge:96-110, manifest.json:43-50; show exit 4 -> README.md:481-483; doctor exit 1/0 + warnings -> scripts/hiddenforge:1536-1549; in-image dispatch set -> entrypoint.py:56-57; AS_TOR su-exec -> entrypoint.py:52-55,58,93-94; doctor --keys-only -> entrypoint.py:90-92, scripts/hiddenforge:1360; vanity.py -> entrypoint.py:86-87; image KEYS_DIR env -> Dockerfile:43; age/gpg not in image -> Dockerfile:44-45; docker run examples -> README.md:89-90; env vars -> scripts/hiddenforge:62,66,195,487-500; doctor checks list -> scripts/hiddenforge:1381-1549; seccomp fail -> :1412-1415; systemd checks -> :1246-1277,1295-1299,1218-1233; host-network DNS check -> :1493-1505; non-host dns check -> :1506-1511; setup runtime in-image 11 not status/verify-image/sbom -> entrypoint.py:56-57 -->
