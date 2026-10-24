# Client Networking and State

> **Reviewed develop:** October 24, 2026. Use the matching client and server announced for your testing round.

Rabbit Lands uses the game's framed binary protocol over direct TCP, with optional native verified TLS. Downloading an update over HTTPS is a separate connection from gameplay.

## Preserve contracts

Inspect `godot-client/src/network/protocol.gd` and the matching focused fixtures before changing framing or a payload. Handle fragmented headers, combined packets, invalid lengths, and capability-gated extensions. Keep the baseline packet shape usable by clients that have not negotiated a newer extension.

The server supplies authoritative movement, combat, inventory, economy, and character state. A client request is a request, not evidence that its outcome succeeded. UI capability events used by tutorials must not fabricate successful casts, crafts, or transfers.

## Security and compatibility

Password-containing frames are sensitive and must never be printed. Keep diagnostics limited to useful states, error codes, and redacted context. Preserve certificate and hostname verification for TLS connections; a development certificate procedure is separate from public deployment.

Build identity and capabilities solve different problems. The client declares packaged history for release compatibility, while negotiated capabilities determine supported state messages. Neither declaration is proof that an executable is trustworthy for anti-cheat purposes.

Some coordinate-profile helpers reserve packet identifiers without being connected to normal dispatch. Check actual capability advertisement and handlers before documenting a codec as live gameplay behaviour. Stable `ELORIA_*` identifiers can remain valid Rabbit Lands contracts.

Continue with [Testing](Client-Testing-and-Packaging), [Troubleshooting](Troubleshooting), and the public [project identity](Project-Identity) reference.

## Current capability dependent UI

Gauntlet ready checks, loot ledgers, mount selection/coats and remote service previews depend on matching client/server capability contracts. A stale snapshot or repeated reply must not duplicate an allocation, purchase or exit. Normal connections always verify TLS; the plain local developer launch remains explicit and is not saved as a player option.

## Source references

- [godot-client/README.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/b7810dc0937c073a9e3a223dce14f4e3dda91f3f/godot-client/README.md)
- [docs/client-updates.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/b7810dc0937c073a9e3a223dce14f4e3dda91f3f/docs/client-updates.md)
- [docs/PROJECT-IDENTITY.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/b7810dc0937c073a9e3a223dce14f4e3dda91f3f/docs/PROJECT-IDENTITY.md)

---

[Wiki home](Home) · [Project identity](Project-Identity)
