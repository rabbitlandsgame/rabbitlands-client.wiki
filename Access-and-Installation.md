# Access and Installation

> **Documentation baseline:** October 15, 2026.

Use the build supplied for your testing round. A downloadable client and a reachable server must be announced together; owning the Rabbit Lands domain does not mean public play is open.

You can also [build and run the public client from source](Build-from-Source). The guide has separate [Windows instructions](Build-from-Source#windows) and [Linux instructions](Build-from-Source#linux), including optional standalone packages. You still need access to a compatible game server.

## Obtain a build

Check the project's Discord announcements for access. If testing is restricted, request the appropriate tester role and use that round's builds and connection instructions. Download only the package linked by the project. Windows and Linux packaging are supported; this wiki does not identify a currently published player download.

Windows packages may be provided as an installer or an archive. Complete the installer, or extract the whole archive before launching. Keep the launcher and its accompanying files together. On Linux, extract the complete package and use its supplied launcher. Player packages do not require a separate Python installation or Godot editor.

## Launch and connect

Start **RabbitLands.bat**, **RabbitLands.sh**, or the installer shortcut. Enter the round's hostname, port, and encryption setting. The configured canonical hostname is `game.rabbitlandsgame.com`; its public availability still requires deployment verification. Local development remains available separately.

The client supports direct TCP and verified TLS. When staff provide a TLS endpoint, select **Encrypted connection (TLS)** and use its announced port. Leave certificate verification enabled. A website address is not a substitute for the game's connection settings.

Create your character through the native client screen, then follow [Your first session](Player-Quickstart). If the server requires a different build, follow the update prompt rather than trying to bypass compatibility checks.

## If launch fails

Try the supplied [compatibility and safe-mode launchers](Troubleshooting). Keep the exact error, build identity, and launch mode for a report. Review logs before sharing them; local file paths may appear in engine output.

Continue with [Updates and recovery](Updates-and-Recovery) and [Reporting problems](Reporting-Problems).

## Source references

- [docs/client-updates.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/docs/client-updates.md)
- [docs/client-compatibility.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/docs/client-compatibility.md)
- [docs/PROJECT-IDENTITY.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/docs/PROJECT-IDENTITY.md)

---

[Wiki home](Home) · [Project identity](Project-Identity)
