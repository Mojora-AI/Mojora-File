# Dependencies and licensing boundary

This repository ships only the Mojora source modifications as an audit-friendly patch and their licensing/verification documentation. No third-party module, frontend package, upstream asset, plugin binary, WASM payload, font, system image, installer or runtime data is bundled.

The pinned upstream contains Go dependency manifests (`backend/go.mod`, `backend/go.sum`) and frontend `pnpm-lock.yaml` and several independent asset notices. All these files are byte-identical between the audited fork and upstream, and are not changed by the patch. Their exact upstream Git blob hashes are listed in UPSTREAM-PINS.tsv. Added imports reference the existing filex internal packages, Go standard library, and the already-declared Testify library (tests only). No new module or frontend dependency was introduced.

Upstream's original root MIT license is provided here. For a full upstream checkout, retain its existing license/notice files, including:

- `backend/internal/thumb/svgwasm/NOTICE` (SVG WASM dependencies).
- `packages/core/src/assets/fonts/LICENSE-Apache-2.0.txt`.
- `packages/core/src/assets/fonts/LICENSE-OFL-1.1.txt`.

A separate audit of actual resolved dependencies, distribution licenses, third-party notices, trademark/asset rights, and a complete software bill of materials is required for a full binary or image distribution. This source-patch release avoids redistributing those artifacts and does not claim their license clearance. Build and runtime requirements remain those of the pinned upstream and are maintained by the upstream project.
