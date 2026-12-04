# PixelbankStudio Plugin contributor guide

This repository owns the public installable MCP bridge, creative-workflow skill and public contracts. PixelbankStudio owns the remote service, identity, user assets and credits, so private service source, deployment secrets, operational data and user data never belong here.

## Layout and versions

- Root marketplace entries select `plugins/pixelbank`, a self-contained installation with manifests, skills, contracts and the bundled MCP bridge.
- Keep the workspace, package, host manifests and marketplace versions aligned. A layout or naming correction does not require a version bump.
- Plugin distribution decisions are indexed in `docs/adr/.mapping.json`. Read the owning decision before changing the supported installation or publication contract.

## Verification

- `bun run check` covers manifest validation, typechecking, bundle generation and tests; it must pass before you claim completion. Use the exact `.bun-version`; the Dev Container matches CI.
- Bun runs compatible `node:` APIs; Node, npm, tsx and esbuild are not required tooling. Keep type checking, file-safety assertions and portable bundle tests intact.
- Test contract-relevant success and failure behavior with signed synthetic credentials, isolated local fixtures and fake processing. A test request does not authorize paid inference or deployment.

## Git and releases

- Local commits do not authorize remote creation, renaming, pushing, releases or approval requests. Preserve all existing Git/security hooks.
- Push and publish only from the release container, which isolates the GitHub credential and enforces the receipt check: `bash scripts/container-git.sh push …` and `bash scripts/container-release.sh vX.Y.Z` (see `docs/releases.md`). Never push from the host, bypass the receipt check, force-push, or overwrite a tag, release or asset. Pass the GitHub credential only over standard input as the scripts do.
- Release notes describe user-visible changes in both English and Korean and belong in the ignored `.release/` directory.

## Security invariants

- Follow the approved PixelbankStudio MCP contract. Browser OAuth uses a dedicated public Cognito client and PKCE S256; never accept a password or token in tool arguments.
- Every operation preserves ownership, scopes, consent, stable operation identity and original workflow provenance.
- Local callback listeners bind only to loopback. Remote production origins are fixed and verified; there is no arbitrary API proxy or automatic environment fallback.
- Default-browser workspace opening must not control a user's existing active tab or keyboard.

## Documentation and brand

- The official customer-facing name is **PixelbankStudio** and the plugin title is **PixelbankStudio Plugin**; do not shorten the brand in copy. Keep the repository name `pixelbank-plugin` and published machine identifiers stable.
- Root and plugin READMEs cover installation and usage of PixelbankStudio only; developer instructions go in `docs/`. Preserve original third-party copyright and license notices in their dedicated files.
- Maintain public documentation in English and Korean together, with reciprocal language links. Root and installed-package READMEs have `README.md` and `README.ko.md` counterparts with aligned screenshots, captions, setup steps and material limitations.
- Agent instructions and code comments use English. Keep inline comments short.
