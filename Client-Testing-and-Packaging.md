# Client Testing and Packaging

> **Reviewed develop:** October 24, 2026. Use the matching client and server announced for your testing round.

Run focused checks for the area you change, then inspect the rendered result when appearance or interaction is involved. The historical suites remain available for manual use; they are not blanket merge requirements.

## Choose relevant checks

Use the maintained client tests for the affected protocol, input, UI or asset contract. A successful headless load is useful runtime evidence, while visible layout, animation, fit and navigation also require the relevant rendered review. Preserve current checksums and do not silently rewrite hash-bound authoring inputs.

For source launch and personal packages without project signing credentials, follow [Build from source](Build-from-Source). Older migration reports are dated evidence, not a permanent statement that every current import fails or succeeds.

## Desktop release tooling

Current develop includes **Build desktop release** for Windows and Linux, triggered by pushes to master or manual dispatch. Both jobs use the same commit; finalization verifies their receipts before publishing. The normal workflow now includes native runtime and prepared-resource qualification. It does not impose the historical game suites as mandatory merge checks.

The current [runner reference](https://github.com/rabbitlandsgame/rabbitlands-client/blob/b7810dc0937c073a9e3a223dce14f4e3dda91f3f/docs/runner-builds.md) explains the public build contract, independent packages, native cache validation and final-package checks. The [update reference](https://github.com/rabbitlandsgame/rabbitlands-client/blob/b7810dc0937c073a9e3a223dce14f4e3dda91f3f/docs/client-updates.md) describes signed packages and helper behavior. Hosted build completion and target-hardware visual/performance review remain separate checks.

Private signing-key custody, production server enforcement, operational publication and recovery procedures belong in the private maintainer handbook. Do not put keys, credentials or private configuration into source or player packages. No release is started by these documentation changes.


---

[Wiki home](Home) · [Gameplay updates](Gameplay-Updates) · [Reporting problems](Reporting-Problems)
