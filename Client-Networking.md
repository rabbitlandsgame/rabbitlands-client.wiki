# Client Networking and State

> **Documentation baseline:** October 15, 2026.

Rabbit Lands uses the game's framed binary protocol over direct TCP, with optional native verified TLS. Downloading an update over HTTPS is a separate connection from gameplay.

## Preserve contracts

Inspect `godot-client/src/network/protocol.gd` and the matching focused fixtures before changing framing or a payload. Handle fragmented headers, combined packets, invalid lengths, and capability-gated extensions. Keep the baseline packet shape usable by clients that have not negotiated a newer extension.

The server supplies authoritative movement, combat, inventory, economy, and character state. A client request is a request, not evidence that its outcome succeeded. UI capability events used by tutorials must not fabricate successful casts, crafts, or transfers.

## Security and compatibility

Password-containing frames are sensitive and must never be printed. Keep diagnostics limited to useful states, error codes, and redacted context. Preserve certificate and hostname verification for TLS connections; a development certificate procedure is separate from public deployment.

Build identity and capabilities solve different problems. The client declares packaged history for release compatibility, while negotiated capabilities determine supported state messages. Neither declaration is proof that an executable is trustworthy for anti-cheat purposes.

Some coordinate-profile helpers reserve packet identifiers without being connected to normal dispatch. Check actual capability advertisement and handlers before documenting a codec as live gameplay behaviour. Stable `ELORIA_*` identifiers can remain valid Rabbit Lands contracts.

Continue with [Testing](Client-Testing-and-Packaging), [Troubleshooting](Troubleshooting), and the public [project identity](Project-Identity) reference.

## Source references

- [godot-client/README.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/godot-client/README.md)
- [docs/client-updates.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/docs/client-updates.md)
- [docs/PROJECT-IDENTITY.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/docs/PROJECT-IDENTITY.md)

---

[Wiki home](Home) · [Project identity](Project-Identity)
