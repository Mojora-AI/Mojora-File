# Mojora File

Mojora File is an independent, source-code patch edition based on the open-source file management server [filex](https://github.com/BRF-Tech/filex) by BRF Tech, pinned to **v0.57.6**. It hardens the upstream file-writing and upload paths and changes optional external-service and protocol defaults. The underlying application, API and web interface are filex; the Mojora code is the audited patch.

## What changes

- Local storage: atomic write behavior (including pre-commit validation and tests).
- WebDAV: incomplete upload refusal and abandoned spool cleanup.
- S3: data integrity checks before atomic commit and added tests.
- Synchronization and internal path exclusions.
- Configuration: optional services and protocols disabled by default, including external update/plugin checks and web push; tests explicitly cover defaults.

The patch changes 20 files, including 4 new files. It contains 714 inserted and 57 deleted lines relative to the exact upstream pin.

## Reproduce the source

Use a fresh clone of the upstream repository. These commands do not run a server or deploy anything.

```sh
git clone --branch v0.57.6 https://github.com/BRF-Tech/filex.git
cd filex
git checkout --detach 7f202bf7116f77bacff611a0f3565c15e7f9ed9c
git apply --check /path/to/mojora-file/patches/0001-mojora-integrity-hardening.patch
git apply /path/to/mojora-file/patches/0001-mojora-integrity-hardening.patch
```

See upstream build instructions and license notices. No compiled binaries, plugins, upstream multimedia, fonts, deployment stack, NAS configuration, logs or data are included. The patches are deliberately separate from private operational material.

## Verification and limits

The patch was checked and applied to exact, pristine upstream source blobs; all 20 resulting changed/new files matched the pinned audited fork bytes. No complete build, deployment, full application security audit or live NAS test was run for this public source edition. Do not treat this publication as production certification. For builds and execution, use an isolated test environment; never experiment on a production NAS or use an irreplaceable dataset.

## License and attribution

BRF Tech retains copyright of original filex source under the MIT license. The original MIT text is in LICENSE. Mojora AI's modifications are MIT under LICENSE-MOJORA. Third-party components retain their own licenses. See NOTICE and DEPENDENCIES.md.
