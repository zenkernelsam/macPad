# Fork upstream merge — 2026-12-20

Merge source: DCMMC/macPad main at 134608da393a25f23d3921f616c3902b688b8f09.
Fork baseline: zenkernelsam/macPad main at 763826e1a10373960e5a8d6f3e3d16655e47bbd4.
Common ancestor: a18da08455d8aac96d53b6fe2a00699c4b97f56c.
The upstream side contributes 73 commits. Both histories are retained.

## Conflict decisions

- Keep both runtime-switch inventories and package source mappings.
- Use upstream's shared desktop-service name/transport modules and its
  connection-owned singleton activation tracking. Preserve the fork's
  system-scope TCC mapping and bootstrap FileCoordination/ProgressReporting
  check-in mappings; native user tccd remains unmapped.
- Preserve the fork's MTLCompilerService flat-bundle registration in both
  early and shared-cache constructors; retain upstream's new shared routes.
- Keep exact-window/global-surface input validation and endpoint routing,
  adding upstream GameButtons handling and cursor-return behavior on the
  proxy route only.
- Create upstream's arm64/arm64e loader dependencies from the fork's
  package-published macOS provider, never from native iOS libsubstrate.
  Publish the verified provider before splitting the loader copies.
- Extend the existing route and package tests for the combined contracts.

## Validation

- libmachook: arm64 and arm64e compiled and linked with the local Theos/Xcode
  toolchain; the final library contains both architectures.
- MacWSHost, macwshostd, macwsinputd and macwsworkspacectl compiled and linked
  for arm64.
- Updated/new test modules: 567 tests passed, 8 skipped, excluding specific
  tests already identified as failing on the baseline and rerun separately.
- Conflict-focused XPC, preferences, provider/package, loader-slice and input
  route tests: 49 passed.
- TCC lifecycle tests: 27 passed on their final independent run.
- Protocol validator and runtime-switch audit passed; changed shell scripts
  passed bash syntax checks.
- Merge edits and imported source pass whitespace/conflict checks. An
  upstream historical MoltenVK patch file contains space-before-tab context;
  all imported patch files remain byte-for-byte identical to upstream.

The initial complete misc suite ran 1,177 tests: 16 failures, 17 errors,
10 skipped. The merge-specific XPC constructor fixture failure was fixed
and rerun successfully. Remaining failing cases were reproduced on the
unmerged upstream or original fork, including existing source-extraction
fixtures, missing Node, shell timeout fixtures and local AMD Metal pixel
controls. This is not a claim that the complete suite is green.

No installation, device operation, WindowServer launch or runtime pixel/input
acceptance was performed. The existing device-work pause remains in effect.
