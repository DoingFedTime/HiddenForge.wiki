# Backing Up Your Onion Address

Your `.onion` address is a private key on disk. Keep the key and you keep the address forever. Lose it and the address is gone permanently, with no recovery, no reset, and no support ticket that can bring it back. This page is short because the rule is simple, but it's the most important operational thing here.

## What the address actually is

When you started HiddenForge, it created a folder for your service inside the directory you mounted (in the Quickstart, that's `./tor-keys`). Inside it:

```
tor-keys/mysite/
├── hostname                 # your .onion address, in plain text
├── hs_ed25519_secret_key    # the private key: THIS is the address
└── hs_ed25519_public_key
```

The `hostname` file is just a readable copy of the address. The address is really `hs_ed25519_secret_key`. Whoever has that file controls the address; whoever loses it loses the address.

## Back it up now

Once the container has started, each service folder belongs to the container's `tor` user and is private (mode `0700`), so your own account can't read the key. A plain `tar` as yourself would fail on it or, worse, leave it out. Use the `hiddenforge` CLI (see the [README](https://sambent.dev/sam/HiddenForge)); it encrypts the archive and refuses to write one that is missing a key:

```bash
# Docker: run it as root so it can read the tor-owned folders
sudo hiddenforge backup --keys ./tor-keys --out ./keys-backup.tar.age

# rootless Podman: run it inside Podman's user namespace instead
podman unshare hiddenforge backup --keys ./tor-keys --out ./keys-backup.tar.age
```

It uses `age` (asks for a passphrase) or `gpg` (`--tool gpg --passphrase-file FILE`, for scripts). `age` always produces authenticated encryption; `gpg` does when it supports AEAD, and otherwise falls back to CFB with an integrity check unless you pass `--require-aead`, which refuses that fallback. Unauthenticated `openssl` encryption is refused.

Then move that file off the server, to storage you control. Treat it like the private key it is:

- **Encrypt it.** Anyone who reads `hs_ed25519_secret_key` can impersonate your service.
- **Keep it offline.** Don't leave the only copy on the same machine that's serving it.
- **Don't email it, paste it, or sync it to a third-party cloud** in the clear.

## Restoring

To bring an address back on a new machine, restore the key folder before you start the container:

```bash
mkdir -p tor-keys
hiddenforge restore --keys ./tor-keys --input ./keys-backup.tar.age
```

(Prefix it with `sudo`, or `podman unshare`, when restoring into a key folder a container has already used.) `restore` refuses to overwrite existing keys unless you pass `--force`, and even then it moves the old ones aside rather than deleting them. HiddenForge never overwrites an existing key either, so the container picks up the restored key and serves the same `.onion` as before; the project's tests check that a backup restores to the same address.

## Choosing your address in advance (optional, higher-effort)

By default the address is random. If you want a specific prefix (a "vanity" address), or you don't want the key ever generated on the serving machine, you can create the key elsewhere and mount it:

- Generate a vanity key offline with the generator built into the image: `hiddenforge vanity --prefix <prefix> --name <service> --keys ./tor-keys`. `--bench` first tells you how long a prefix will take on your machine; every extra character multiplies it by 32. Or generate an ordinary key on an air-gapped machine.
- Place the resulting `hs_ed25519_secret_key` (with its public key and hostname) into `tor-keys/<service>/` before the first start. HiddenForge makes a folder you created private and hands it to Tor itself.

This keeps the private key from ever being created on the internet-connected host, which matters if your threat model includes the serving machine being seized or compromised.

## The one thing to remember

If you take nothing else from this wiki: **back up the key folder, encrypted and offline, before you tell anyone your address.** Everything else here can be rebuilt. That can't.
