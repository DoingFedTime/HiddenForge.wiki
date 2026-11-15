# What Changed from 2.1.1 to 2.1.6

2.1.x is superseded by **3.0.0** (see [What Changed in 3.0.0](What-Changed-in-3.0.0)); within 2.1.x the last release is **2.1.6**. The software in the image (Tor, Vanguards, the entrypoint, the CLI and the pinned packages) is the same as in 2.1.0, except that 2.1.3 updates the Python runtime, 2.1.4 updates Tor and adds the license text and labels to the image, 2.1.5 updates libexpat and 2.1.6 updates musl. 2.1.1 and 2.1.2 change only how the image is built.

Upgrading from any earlier 2.1.x release needs nothing: same compose file, same keys, same address. Pull the new tag and recreate the container. Coming from 2.0.4, read [What Changed in 2.1.0](What-Changed-in-2.1.0) first.

| Release | What it changed | Status |
|---|---|---|
| 2.1.1 | Every `COPY` in the Dockerfile states its file mode, so the build no longer depends on the builder's umask. Clones of the same commit under umask 007 and 022 now build the same digest, and the CI reproducibility job compares exactly those two builds. | Do not deploy. It created `/opt/hiddenforge` and `/usr/local/bin/tests` with mode 0644, so no non-root user could enter them. |
| 2.1.2 | Creates those two directories 0755 before copying into them. The machine contract at `/opt/hiddenforge/manifest.json` is now readable by every user (it was 0660 in 2.1.0). A test fails on any `COPY` into a directory nothing created first. | Superseded by 2.1.3. |
| 2.1.3 | Updates `python3` from 3.12.15-r0 to 3.12.16-r0, which clears CVE-2026-115557. Alpine had pruned the old pin, so the image could not be rebuilt from source until it moved. | Superseded by 2.1.4. |
| 2.1.4 | Updates Tor from 0.4.9.14-r0 to 0.4.9.15-r0, because Alpine no longer carries the old version and the image could not be rebuilt from source. The GPL-3.0 text is now in the image, with standard image labels. | Superseded by 2.1.5. |
| 2.1.5 | Updates libexpat from 2.9.0-r0 to 2.10.0-r0, which clears CVE-2026-117610 and CVE-2026-118370. The library is now pinned explicitly. | Superseded by 2.1.6. |
| 2.1.6 | Updates musl, the C library, from 1.2.5-r23 to 1.2.5-r24, which clears CVE-2026-107891. Trivy reports no finding at any severity. | Superseded by 3.0.0. |

## Signing status

2.1.0 to 2.1.6 are signed with ML-DSA-65 only. Verify with `hiddenforge verify-image --allow-pq-only`; see [Verifying the Image](Verifying-the-Image).

The full record is in the [CHANGELOG](https://sambent.dev/sam/HiddenForge/src/branch/master/CHANGELOG.md).
