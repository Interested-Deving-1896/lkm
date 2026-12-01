# Kernel ecosystem integration contract

## Purpose
LKM is the host-side kernel manager and lifecycle interface for kernels produced by LKF and by the LiqXanMod, Liquorix, and XanMod build pipelines. It should discover, inspect, install, hold, remove, and report kernel packages using the host's native package-management and bootloader facilities.

## Responsibility boundaries
- LKF and kernel build projects: build and package artifacts; publish a manifest describing their origin and contents.
- LKM: inspect host capabilities, discover available and installed kernels, validate package metadata, present safe lifecycle operations, invoke native package backends, and report outcomes.
- Assurance: verify build, security, boot, and performance evidence before a package is marked release-approved.
- CI: must not install or remove a runner's active kernel during ordinary build/test workflows.

## Integration contract
1. LKM consumes published packages and build manifests; it does not rebuild a kernel as part of package installation.
2. LKM's LKF build provider is optional and used only for explicitly requested local builds. It must be unavailable with a clear reason when the lkf executable or a compatible LKF version is absent.
3. Provider calls use argument arrays, isolated output directories, bounded execution, streamed logs, and explicit non-zero exit handling.
4. Installation is a distinct, user-confirmed operation. No automatic install, bootloader mutation, reboot, purge, or kernel removal during discovery or build.
5. Before installation, validate architecture, package format, metadata, kernel version, required modules/headers, free space, and whether the operation would replace the running kernel.
6. Preserve at least one known-good bootable kernel and provide rollback where supported.
7. Keep distro-specific package backends behind a common provider interface; unsupported systems fail closed with actionable diagnostics.
8. Report artifact checksum and provenance manifest for each install/remove operation.

## Current integration gap
The inspected main Git tree contains tests/test_lkf_bridge.py importing lkm.core.providers.lkf_build, while the recursive tree did not contain the lkm Python package directory declared by pyproject.toml as the wheel package source. Restore or reconcile that source tree before treating bridge tests or the Python package as executable evidence. Do not create a duplicate implementation in a kernel build repository.

## Required acceptance evidence
- provider unit tests with subprocess/filesystem calls mocked;
- integration tests using disposable package fixtures;
- missing/incompatible LKF, malformed manifest, unsupported architecture, and interrupted-build tests;
- package-manager backend tests for each supported distro family;
- safety tests proving discovery is read-only and install/remove require explicit action;
- rollback and known-good-kernel preservation tests;
- CLI and optional GUI flows reporting the same operation state.

LKM is not the authoritative source of kernel patches, build configurations, or release acceptance policy. It must not mutate a live host merely because a build artifact exists.
