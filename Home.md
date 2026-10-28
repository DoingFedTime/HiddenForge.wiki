# HiddenForge

HiddenForge runs a Tor onion service (a `.onion` site) inside a locked-down container, so the machine hosting your site never has to be exposed to the internet. You point it at your web app, it hands you a `.onion` address, and your visitors reach you over Tor.

It ships with the safety settings already turned on: the guard-protection addon (Vanguards), Tor's built-in sandbox, proof-of-work flood defenses, a read-only filesystem, and dependencies pinned to exact versions, with hashes for the Python packages and the vanity generator's source. You don't have to be a Tor expert to run it safely. This wiki explains what every piece does, so you can check each one yourself.

## Start here

- **[What HiddenForge Is](What-HiddenForge-Is)**: what problem it solves, and who it's for.
- **[Quickstart](Quickstart)**: get a working `.onion` in a few minutes.
- **[How It Works](How-It-Works)**: what happens from container start to a live address.
- **[What Changed in 2.1.1, 2.1.2 and 2.1.3](What-Changed-in-2.1.1-and-2.1.2)**: the current release, and upgrading from 2.1.0.
- **[What Changed in 2.1.0](What-Changed-in-2.1.0)**: upgrading from 2.0.4, and what to change in your compose file.

## Going deeper

- **[The Security Model](Security-Model)**: what protects you, and the limits.
- **[Verifying the Image](Verifying-the-Image)**: check the image is really ours before you run it.
- **[Reproducing the Build](Reproducing-the-Build)**: build it yourself and get the same digest.
- **[The hiddenforge CLI](The-hiddenforge-CLI)**: setup, status, doctor, backups and the machine contract.
- **[Rootless Podman](Rootless-Podman)**: the strongest isolation, and how to make it survive a reboot.
- **[Backing Up Your Onion Address](Backing-Up-Your-Onion-Address)**: don't lose your address.
- **[Upgrading Safely](Upgrading-Safely)**: move to a new version, keep the same address.
- **[Running Multiple Services](Running-Multiple-Services)**: several `.onion` sites from one container.

## When something's wrong

- **[Troubleshooting](Troubleshooting)**: the usual problems and their fixes.
- **[OPSEC: Mistakes That Deanonymize You](OPSEC-Mistakes)**: the errors that undo all of this.
- **[FAQ](FAQ)**: quick answers.
