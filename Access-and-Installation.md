# Access and Installation

> **Documentation baseline:** October 18, 2026.

Use the build supplied for your testing round. A downloadable client and a reachable server must be announced together; owning the Rabbit Lands domain does not mean public play is open.

You can also [build and run the public client from source](Build-from-Source). The guide has separate [Windows instructions](Build-from-Source#windows) and [Linux instructions](Build-from-Source#linux), including optional standalone packages. You still need access to a compatible game server.

## Obtain a build

Official Windows and Linux player builds are distributed through [Rabbit Lands client Releases](https://github.com/rabbitlandsgame/rabbitlands-client/releases). **Only the current compiled build is kept there**; updates replace its download files. Open the current release and expand **Assets**. Its release notes identify the supported downloads and the client commit. Use the server settings announced for your testing round. The automatically generated **Source code** archives are for developers; players should use the platform downloads below. If no player release is available yet, use the [source-build guide](Build-from-Source) or wait for the testing announcement.

Check the project's Discord announcements for server access. If testing is restricted, request the appropriate tester role and use that round's release and connection instructions. Player packages do not require a separate Python installation or Godot editor.

### Windows x86_64

1. Download the current release's **`RabbitLands-Windows-…-setup.exe`**.
2. Run it with an internet connection. Setup downloads and verifies the matching game files automatically; you do not need to download the update parts yourself.
3. Complete setup. It installs for your Windows user without administrator rights.
4. Start **RabbitLands** from the Start menu shortcut so the restart updater runs.

Always obtain setup from the current release. An older setup executable may no longer find its downloads after the compiled build is replaced. Setup uses prepared game files from GitHub Releases, so players do not need Godot or the repository's source archive.

### Linux x86_64

Download the release's **`RabbitLands-Linux-….tar.gz`**. If the game is too large for one GitHub asset, download **every** numbered **`.tar.gz.001`, `.002`, …** part from that release into one folder instead. Use the exact extraction command in the release notes: it either extracts the single archive or joins the numbered parts while extracting.

Extract into a user-owned folder such as `~/Games`, open the resulting **RabbitLands-Linux-…** folder, and run:

```sh
./RabbitLands.sh
```

The archive preserves executable permissions. Keep the full extracted game folder together, including its updater and `eloria-assets` directory.

### Mac and Steam availability

The build tools now support native Mac packaging and Steam-managed desktop delivery. Use a Mac package only when the current release actually offers it, and follow its release instructions. Steam support in the tools does not announce a store launch or testing entitlement. The package or store launcher supplied for your round determines its update flow.

### Verify downloads

The release includes **SHA256SUMS**. Compare each downloaded file's SHA-256 with its entry before running setup or extracting. On Windows, use `Get-FileHash <filename> -Algorithm SHA256` in PowerShell; on Linux, use `sha256sum <filename>`.

The platform JSON manifests and **`.update.zip.###`** files are downloaded by the game's automatic updater. Use the installer or Linux archive above for your initial installation.

## Launch and connect

Start **RabbitLands.bat**, **RabbitLands.sh**, or the installer shortcut. Use the server address announced for your testing round. The client defaults to verified TLS at `game.rabbitlandsgame.com:2001`; public availability still requires deployment verification. Local development remains available separately.

The client verifies the server's certificate and hostname. A website address is not a substitute for the game's connection settings. Unencrypted loopback development requires the explicit option documented in the [source-build guide](Build-from-Source).

Create your character through the native client screen, then follow [Your first session](Player-Quickstart). If the server requires a different build, follow the update prompt rather than trying to bypass compatibility checks.

## If launch fails

Try the supplied [compatibility and safe-mode launchers](Troubleshooting). Keep the exact error, build identity, and launch mode for a report. Review logs before sharing them; local file paths may appear in engine output.

Continue with [Updates and recovery](Updates-and-Recovery) and [Reporting problems](Reporting-Problems).

## Source references

- [docs/client-updates.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/272cefd9253ad13a9f720f2fcc63e4299356137a/docs/client-updates.md)
- [docs/client-compatibility.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/008e44941cecbf7a64516361bcb43cc593e7ae9a/docs/client-compatibility.md)
- [docs/PROJECT-IDENTITY.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/008e44941cecbf7a64516361bcb43cc593e7ae9a/docs/PROJECT-IDENTITY.md)

---

[Wiki home](Home) · [Project identity](Project-Identity)
