# FAQ

**What is HiddenForge, in one sentence?**
A hardened container that turns a web app you already run into a Tor `.onion` service, without exposing the server.

**Do I need to know Tor to use it?**
No. Point it at your app with one environment variable and it handles the Tor side. To trust it, read [How It Works](How-It-Works) and [The Security Model](Security-Model).

**Docker or Podman?**
Both. There's a compose file for each. Rootless Podman needs slightly different capabilities, which the Podman compose file already sets. Two things are Podman-specific, and the README's Podman section walks through both: run it with Docker Compose on the Podman socket (the only way every resource limit is applied), and enable linger plus `podman-restart.service` once, or it won't come back after a reboot.

**How long until my address is live?**
A few minutes on first boot. Tor has to bootstrap fully and publish the service. The container reports "healthy" only when it's reachable, so wait for that.

**Can I choose my `.onion` address?**
Yes, optionally. The image ships a vanity-prefix generator (`hiddenforge vanity --keys DIR`, or run the image with `vanity --out DIR`); generate the key offline and put it in your key folder before first start. See [Backing Up Your Onion Address](Backing-Up-Your-Onion-Address).

**Will upgrading change my address?**
No, as long as you keep your key folder. Upgrades never touch existing keys. See [Upgrading Safely](Upgrading-Safely).

**Can I run more than one site?**
Yes. Each `*_TOR_SERVICE_HOSTS` variable is its own independent `.onion`. See [Running Multiple Services](Running-Multiple-Services).

**Can I use this to browse anonymously?**
No. It publishes a service; it is not a client proxy. The SOCKS proxy is deliberately off.

**Is my server's IP hidden from visitors?**
Yes, that's the core purpose. Visitors reach you through Tor's rendezvous mechanism and never learn your server's address. But this only holds if you don't undo it; see [OPSEC: Mistakes That Deanonymize You](OPSEC-Mistakes).

**Does it make my service a Tor relay?**
No. It's configured to never relay or exit other people's traffic.

**Should I turn off Docker's seccomp (`seccomp=unconfined`)?**
No. 2.0.4's compose files set it, and 2.1.0 removed it. The runtime's default profile and Tor's own sandbox stack, and the shipped compose files keep both. See [The Security Model](Security-Model).

**What if Vanguards doesn't start?**
Your service still works on Tor's built-in vanguards-lite protection. It's degraded, not down, and HiddenForge keeps retrying it. `hiddenforge status` reports it as not ready until the addon is back.

**Is this good enough for a high-risk, long-lived service?**
It's a strong default, but there's a limit around deep guard protection for long-lived services. Read the "limits" section of [The Security Model](Security-Model) before betting something serious on it.

**How do I know the image is really yours and not tampered with?**
Verify the signatures (post-quantum ML-DSA-65 and a YubiKey hardware key; for 2.1.0 only the ML-DSA half is published so far, see [What Changed in 2.1.0](What-Changed-in-2.1.0)) and, if you want, reproduce the build yourself. See [Verifying the Image](Verifying-the-Image).

**Where does it get published?**
The maintainer's own registry at `sambent.dev/sam/hiddenforge`, and Docker Hub at `doingfedtime/hiddenforge`. Both serve the identical digest.

**Something's broken. Where do I start?**
`hiddenforge status --json`: it says whether the service is ready and, if not, why. Container logging is off by design, so `docker compose logs` shows nothing. Then [Troubleshooting](Troubleshooting).
