# Troubleshooting

> **Documentation baseline:** October 15, 2026.

Record the exact problem before changing several settings. A successful login followed by an empty or blue world can involve graphics, a camera, missing content, delayed loading, or missing actor state; login alone does not identify the cause.

## Client does not start or the world is blank

Close the client between attempts. Try the package's **RabbitLands (debug console).bat**, then **RabbitLands (compatibility).bat**, then **RabbitLands (safe mode).bat**. Linux equivalents are `RabbitLands-debug.sh`, `RabbitLands-compatibility.sh`, and `RabbitLands-safe-mode.sh`.

Normal rendering uses Forward+. Compatibility selects OpenGL 3.3 before graphics initialization. Safe mode also lowers quality, disables the painted look, bypasses the map cache, and uses original map textures. It preserves saved preferences; it may load more slowly or use more memory and is not necessarily the fastest mode.

Keep the logs from each attempt and note whether login, HUD, minimap, and world were visible. A functioning OpenGL 3.3 driver is still required for compatibility; these packages do not bundle a CPU renderer.

## Connection fails

Check the round's hostname, port, TLS selection, and required build. If no public round is announced, the configured domain may not have a running service. Keep certificate validation enabled. Report the exact connection error rather than repeatedly changing unrelated graphics settings.

## Controls or windows appear stuck

Press Escape to release text entry, close the map or modal window, and check [Controls](Controls). Recenter with Space. Inspect UI scale and window preferences. For a missing listing, clear Exchange filters and refresh before assuming data was lost.

## Locate logs

| System | Normal log |
| --- | --- |
| Windows | `%APPDATA%\Godot\app_userdata\Eloria\logs\client.log` |
| Linux | `~/.local/share/godot/app_userdata/Eloria/logs/client.log`, or the corresponding `$XDG_DATA_HOME` location |

The retained Eloria user-data directory preserves existing settings. Diagnostic launchers also create named logs beside the launcher; preserve them before another run overwrites them. Review logs for personal paths before sharing, and follow [Reporting problems](Reporting-Problems).

## Source references

- [docs/client-compatibility.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/docs/client-compatibility.md)
- [godot-client/README.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/godot-client/README.md)

---

[Wiki home](Home) · [Project identity](Project-Identity)
