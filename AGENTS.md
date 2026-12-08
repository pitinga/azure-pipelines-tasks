# Agent instructions for the pitinga fork

This repository follows the upstream Azure Pipelines Tasks contribution and compatibility contracts. Read [README.md](README.md) and applicable upstream contribution guidance before changes. This policy governs pitinga-owned development branches only; it must not be included in unrelated upstream pull requests or override upstream-required runtime and handler compatibility.

## Language and runtime version policy (mandatory)

- Use the newest generally available Long-Term Support (LTS) release line and its latest supported stable patch for every programming language, runtime, compiler and relevant SDK in active development, build and CI. If the ecosystem has no formal LTS, use its newest stable release that the official maintainers recommend and actively support. Never default to preview, beta, RC, nightly or unsupported versions.
- Before each development cycle, verify the current release and lifecycle against official sources and compare with the repository's pinned versions, CI and build manifests. Keep reproducible, explicit versions and lockfiles; do not substitute unpinned `latest` for a verified version. Report version drift and migrate through the approved development workflow, with compatibility and regression tests.
- Distinguish the development/build toolchain from minimum supported consumer, platform, bytecode/API, upstream or benchmark-fixture compatibility. Preserve those contracts; where the latest LTS cannot be used, document the exact constraint, official evidence, approved temporary exception and migration plan. Existing pinned versions describe the current state, not a permanent exemption from this policy. Do not silently downgrade, change public contracts, or bypass review, CI or release gates.
