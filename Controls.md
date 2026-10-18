# Controls

> **Documentation baseline:** October 18, 2026.

The controls below describe the migrated client. **Settings → Controls** is the place to inspect or change bindings. Movement stops while a text field or several modal windows have focus; close the window or release typing focus when a key appears unresponsive.

| Action | Default control |
| --- | --- |
| Move relative to the camera | W A S D; combine keys for diagonals |
| Request running | Hold Shift while moving |
| Turn the character | Q / E |
| Recenter on foot / toggle gallop while mounted | Space |
| Call, cancel, or dismount the pony | R |
| Full map / minimap | Tab / Alt+M |
| Chat / release typing focus | T / Escape |
| Full chat history | Backtick / tilde |
| Attack selected target | Alt+A |
| Sit or stand | Alt+S |
| Inventory | Ctrl+I |
| Spells and Techniques, last tab | Ctrl+S |
| Techniques tab / technique ring | Ctrl+X / hold Z |
| Manufacturing | Ctrl+M |
| Quest journal | Ctrl+G |
| Statistics / ranging | Ctrl+A / Ctrl+T |
| Help / settings | Ctrl+H / Ctrl+O |

## Movement and camera

WASD samples the current camera orientation, combines the keys, then requests one of the server's eight tile directions. Turning the camera while holding a movement key steers the requested direction. The server still decides whether each movement is legal. Clicking a distant creature can approach it and start combat when you reach attack range; use care when selecting a hostile target.

## Magic controls

Hold Left Shift to open the spell ring. Hover a class and effect, use the displayed numbers, right-click to cycle recipient types, and scroll to change power. Choose the effect and release Shift before aiming. Releasing Shift without choosing dismisses the ring. The **Ring** button offers a mouse-operated alternative. Escape cancels targeting. Movement is suppressed while the ring is open; rebind controls if the shared Shift gestures do not suit your setup.

Alt+number activates a prepared spell or technique shortcut. Spell badges show the saved recipient type and power. Targeted spells always wait for your own target click; Escape cancels. Techniques have their own action-point and cooldown rules. See [Magic](Magic) and [Combat techniques](Combat-Techniques).

Hold Z for the technique ring. Tab opens the map. Settings → Controls includes both rings, conflict notices, and a reset to the default keys. Quick item slots also accept Ctrl+number. While mounted, R calls/cancels/dismounts and Space toggles gallop; see [Mounts and travel](Mounts-and-Travel).

## Windows

Drag title bars to move windows. Inventory and ground bags scale from their lower-right grip; chat and party panels resize and retain their layout. [Interface and settings](Interface-and-Settings) covers display preferences.

## Source references

- [godot-client/README.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/008e44941cecbf7a64516361bcb43cc593e7ae9a/godot-client/README.md)
- [godot-client/src/app/main.gd](https://github.com/rabbitlandsgame/rabbitlands-client/blob/008e44941cecbf7a64516361bcb43cc593e7ae9a/godot-client/src/app/main.gd)
- [docs/magic-tutorial/implementation.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/008e44941cecbf7a64516361bcb43cc593e7ae9a/docs/magic-tutorial/implementation.md)

---

[Wiki home](Home) · [Project identity](Project-Identity)
