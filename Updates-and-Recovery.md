# Updates and Recovery

> **Reviewed develop:** November 7, 2026. Use the matching client and server announced for your testing round.

Rabbit Lands supports signed background downloads and installation when you restart. This requires staff to publish and configure a matching release; the feature itself does not imply a new download or live service is available.

## Reinstall once after the signing key change

Installations from before the signing key change do not update themselves, so every player reinstalls once. An old installation's updater stops with "The release signature could not be verified." and changes nothing. Use the release marked **Latest**; [Access and installation](Access-and-Installation) covers the download.

- **Windows:** close the game, then run the current release's setup. It converts the existing folder and keeps settings, downloading only changed files after a check of the installed files that can take a few minutes. If setup is interrupted or a shortcut says to use the original installer, run the current setup again.
- **Linux:** the helper stops with `Use its original installer` on a folder from before the signing key change. Run that game's old uninstaller first, or pass another parent folder to the helper, and expect a full download.

## Start normally

Use **RabbitLands.bat**, **RabbitLands.sh**, or the installer shortcut so the package's restart updater can run. The game displays download progress, verifies the signed manifest, and verifies the downloaded parts before installation.

The server identifies a particular compatible client build. A newer compatible descendant can remain installed, while an older or divergent build may need the chosen release. This uses build history rather than a filename date. An old package without a complete declaration may require a fresh initial installation.

## Store managed installations

A Steam-managed build uses Steam to own its installed client files and updates. Follow the store or testing round's instructions rather than mixing a standalone updater into that installation. Native Mac packaging is also supported by the tools; use only the package actually supplied in the current release.

## Finish an update

Allow the download to finish and use the offered restart flow. Do not move individual files between old and new packages. Keep the current package until the replacement works, and retain logs if the updater reports a failure. Staff may enforce a required build for new logins while letting existing sessions finish.

## Recover from a problem

Record whether failure occurred during download, verification, restart, or launching the updated game. Keep the error and build identity. Use the testing round's current installer or complete archive if staff direct you to reinstall; use [Troubleshooting](Troubleshooting) for rendering failures after a successful update.

Settings remain in the retained user-data directory. A product rename does not itself mean accounts or character progress were reset. Wipe policies, if any, are announced for a testing round. Never send your password or account token with an update report.

## Package updates and removal

Installations from after the signing key change verify independent packages and download changed ones. Startup can offer a newer published client; the prompt does not apply a download by itself. Use the normal launcher or the supplied standalone updater to complete installation and restart. The standalone updater refuses a folder from before the signing key change; [reinstall once](#reinstall-once-after-the-signing-key-change) instead.

Use **RabbitLands-uninstall.exe** or **RabbitLands-uninstall.x86_64**, or Windows Installed apps for an Inno installation, to remove the game and download cache. The uninstaller asks for confirmation and retains player settings outside the installation. Steam-managed files remain under Steam's update/removal flow.

## Source references

- [docs/client-updates.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/b7810dc0937c073a9e3a223dce14f4e3dda91f3f/docs/client-updates.md)
- [docs/PROJECT-IDENTITY.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/b7810dc0937c073a9e3a223dce14f4e3dda91f3f/docs/PROJECT-IDENTITY.md)

---

[Wiki home](Home) · [Project identity](Project-Identity)
