# Mojora File

**A self-hosted file-management research fork of [filex](https://github.com/BRF-Tech/filex), with focused adaptations for storage integrity and deliberately controlled defaults.**

![Mojora File architecture](assets/architecture.svg)

## Project origin and scope

Mojora File is not a new file manager built from scratch. It is an adaptation of **filex v0.57.6**, created by BRF Tech and released under the MIT License. The pinned upstream revision is [`7f202bf7116f77bacff611a0f3565c15e7f9ed9c`](https://github.com/BRF-Tech/filex/commit/7f202bf7116f77bacff611a0f3565c15e7f9ed9c). The original filex web interface, backend, storage abstractions and protocol implementation are the foundation; the Mojora work is a small, auditable set of changes on this base.

This source-only edition documents and provides those changes separately. It deliberately does not distribute the historical private deployment, operational data, credentials, installer bundles, media, prebuilt executables, or Git history. The upstream implementation and its original notices remain attributable to BRF Tech.

## What the adaptation changes

| Area | Mojora contribution | Intended behavior |
| --- | --- | --- |
| Local writes | Stage writes before promotion; synchronize and rename | Avoid replacing a destination with a partial upload. |
| WebDAV | Upload guard and validation | Avoid accepting incomplete transfers as complete files. |
| S3 integration | Check write completion before committing | Reduce risks from interrupted or incomplete writes. |
| Storage availability | Skip scans when the storage root is unavailable | Avoid treating an unmounted volume as an empty file tree. |
| Configuration | Conservative protocol, plugin, update and web-push defaults | Enable optional services only deliberately. |
| Regression checks | Focused test additions and adaptations | Exercise the changed behavior and the new defaults. |

These are implementation goals, not a guarantee of integrity, availability, or security under every failure mode. The upstream interface and its other functionality are not claimed as new Mojora inventions.

## Technical architecture

The filex web client and supported protocol adapters send operations to the existing Go backend. Mojora adaptations target the write path, scan behavior and default configuration at that boundary. The storage layer remains filex's abstraction: local filesystem and configured storage providers. The design separates a temporary staged write from committing a completed file. The deployment remains an operator responsibility, including authentication, TLS, backups, drive mounts, updates and restore testing.

## Source and verification

Use the exact upstream revision specified above, rather than a moving branch. Apply the included patch to a clean upstream checkout; see [SOURCE.md](SOURCE.md) for the reproducible procedure and scope. No production service is installed by this repository. Review the diff before execution and test it against expendable files/directories in an isolated environment, including aborted uploads, absent storage roots, permissions, concurrent writes, and restoration from backups.

This is a historical source-based research release, not a maintained security guarantee or a production-ready NAS installer. Upstream security advisories and newer versions must be evaluated separately. A full rebuild, complete end-to-end acceptance and deployment are not implied by the publication of a patch.

## Attribution and licensing

- **Original software:** [BRF Tech / filex](https://github.com/BRF-Tech/filex), v0.57.6, MIT License, Copyright (c) 2026 BRF Tech.
- **Adaptations:** Mojora AI. The modifications in the filex tree retain the MIT licensing of that source. The upstream license and notices must remain in any reconstructed source or derivative distribution.
- **Dependencies:** upstream libraries, fonts, bundled components and other third-party materials retain their own license terms. Their acquisition and any binary redistribution require separate dependency/asset review. This repository does not redistribute those upstream binary assets or deployment images.

Mojora File is a separately presented adaptation; it is not an official BRF Tech release, and no partnership or endorsement is implied.

[Original upstream license](https://github.com/BRF-Tech/filex/blob/v0.57.6/LICENSE) · [Mojora AI](https://mojora.ai)
