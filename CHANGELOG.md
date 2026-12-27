# Changelog

All notable changes to this project will be documented in this file.

The format is based on **[Keep a Changelog](https://keepachangelog.com/en/1.1.0/)**, and this project adheres to **[Semantic Versioning](https://semver.org/spec/v2.0.0.html)**.

---

## [Unreleased]

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.17] - 2026-12-27

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - Overlay validation reports indexed issues for malformed collision rules and continues checking later rules without throwing.

- **Security**
  - (placeholder)

## [0.1.16] - 2026-12-13

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-13).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.15] - 2026-12-06

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-06).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.14] - 2026-11-22

- Refresh supported npm dependency and security tooling baselines; preserve runtime API contracts (weekly maintenance, 2026-11-22).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.13] - 2026-10-28

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - Restore approved self-hosted CI for trusted branch pushes and manual runs,
    with regression contracts for runner labels, repository/event guards,
    bounded execution and credential-free checkout; preserve hosted OIDC CD.

- **Security**
  - (placeholder)

## [0.1.12] - 2026-10-25

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-25).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.11] - 2026-10-18

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-18).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.10] - 2026-10-11

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-11).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.9] - 2026-10-04

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-04).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.8] - 2026-09-27

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-09-27).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.7] - 2026-09-20

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-09-20).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.6] - 2026-09-13

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.5] - 2026-09-13

### Changed
- Refresh compatible npm dependencies from the registry for the weekly dependency maintenance wave.


- **Added**
  - (placeholder)

- **Changed**
  - Enforced build and public-package verification through the npm prepublish lifecycle.
  - Bound npm publication to the exact prepared `main` commit after successful push-triggered CI.
  - (placeholder)

- **Fixed**
  - Moved reviewed CI to explicit GitHub-hosted runners with package-manager caching disabled and added exact-branch manual validation.
  - (placeholder)

- **Security**
  - Updated Vitest and its coverage adapter to 4.1.11, clearing the redirect-mock path traversal advisory.
  - Removed the npm write-token path, added a fail-closed npm 11.5.1-or-newer OIDC guard, and denied fork PR code access to self-hosted CI.
  - Pinned patched transitive npm dependencies to clear the current audit baseline.
  - Added fail-closed source and npm-package admission for the administrative contributor registry and pinned the CI/CD runtime to Node.js 24.18.0 LTS.
  - (placeholder)

## [0.1.4] - 2026-06-22

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.3] - 2026-06-21

- **Added**
  - Added Player/System overlay composition contracts for ownership, focus modes, collision rules, and combat-safe reduction under `isekai.player-system.interface.enabled`.
  - Added reusable validation and composition helpers for Party/System overlay planning.

- **Added**
  - Added `@plasius/scene-runtime` package surface for runtime composition and palette adapter contracts.
  - Added composition validation and adapter-driven palette resolution helpers.

- **Changed**
  - Created the public package baseline from the `@plasius/schema` template for the scene package family.

- **Fixed**
  - Established bounded validation for invalid layout ids, duplicate anchors, and malformed ratio surfaces before downstream runtime use.

- **Security**
  - Runtime composition remains fail-closed for malformed manifests and adapter failures are surfaced through diagnostics.

---

[Unreleased]: https://github.com/Plasius-LTD/scene-runtime/compare/v0.1.17...HEAD


[0.1.3]: https://github.com/Plasius-LTD/scene-runtime/releases/tag/v0.1.3
[0.1.4]: https://github.com/Plasius-LTD/scene-runtime/releases/tag/v0.1.4
[0.1.5]: https://github.com/Plasius-LTD/scene-runtime/releases/tag/v0.1.5
[0.1.6]: https://github.com/Plasius-LTD/scene-runtime/releases/tag/v0.1.6
[0.1.7]: https://github.com/Plasius-LTD/scene-runtime/releases/tag/v0.1.7
[0.1.8]: https://github.com/Plasius-LTD/scene-runtime/releases/tag/v0.1.8
[0.1.9]: https://github.com/Plasius-LTD/scene-runtime/releases/tag/v0.1.9
[0.1.10]: https://github.com/Plasius-LTD/scene-runtime/releases/tag/v0.1.10
[0.1.11]: https://github.com/Plasius-LTD/scene-runtime/releases/tag/v0.1.11
[0.1.12]: https://github.com/Plasius-LTD/scene-runtime/releases/tag/v0.1.12
[0.1.13]: https://github.com/Plasius-LTD/scene-runtime/releases/tag/v0.1.13
[0.1.14]: https://github.com/Plasius-LTD/scene-runtime/releases/tag/v0.1.14
[0.1.15]: https://github.com/Plasius-LTD/scene-runtime/releases/tag/v0.1.15
[0.1.16]: https://github.com/Plasius-LTD/scene-runtime/releases/tag/v0.1.16
[0.1.17]: https://github.com/Plasius-LTD/scene-runtime/releases/tag/v0.1.17
