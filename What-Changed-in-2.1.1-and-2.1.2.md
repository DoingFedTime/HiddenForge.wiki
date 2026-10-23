# What Changed in 2.1.1 and 2.1.2

Use **2.1.2**. The software in the image (Tor, Vanguards, the entrypoint, the CLI and the pinned packages) is the same as in 2.1.0. Both releases change only how the image is built.

Upgrading from 2.1.0 or 2.1.1 needs nothing: same compose file, same keys, same address. Pull the new tag and recreate the container. Coming from 2.0.4, read [What Changed in 2.1.0](What-Changed-in-2.1.0) first.

| Release | What it changed | Status |
|---|---|---|
| 2.1.1 | Every `COPY` in the Dockerfile states its file mode, so the build no longer depends on the builder's umask. Clones of the same commit under umask 007 and 022 now build the same digest, and the CI reproducibility job compares exactly those two builds. | Do not deploy. It created `/opt/hiddenforge` and `/usr/local/bin/tests` with mode 0644, so no non-root user could enter them. |
| 2.1.2 | Creates those two directories 0755 before copying into them. The machine contract at `/opt/hiddenforge/manifest.json` is now readable by every user (it was 0660 in 2.1.0). A test fails on any `COPY` into a directory nothing created first. | Current. |

Nothing at runtime reads those paths as a non-root user, so the 2.1.1 defect changed no behaviour.

## Signing status

2.1.0, 2.1.1 and 2.1.2 are signed with ML-DSA-65 only. Verify with `hiddenforge verify-image --allow-pq-only`; see [Verifying the Image](Verifying-the-Image).

The full record is in the [CHANGELOG](https://sambent.dev/sam/HiddenForge/src/branch/master/CHANGELOG.md).
