# Controls

> **Documentation baseline:** October 15, 2026.

The controls below describe the migrated client. **Settings → Controls** is the place to inspect or change bindings. Movement stops while a text field or several modal windows have focus; close the window or release typing focus when a key appears unresponsive.

| Action | Default control |
| --- | --- |
| Move relative to the camera | W A S D; combine keys for diagonals |
| Request running | Hold Shift while moving |
| Turn the character | Q / E |
| Recenter the view | Space |
| Full map / minimap | Tab / Alt+M |
| Chat / release typing focus | T / Escape |
| Full chat history | Backtick / tilde |
| Attack selected target | Alt+A |
| Sit or stand | Alt+S |
| Inventory | Ctrl+I |
| Spellbook | Ctrl+S |
| Manufacturing | Ctrl+M |
| Quest journal | Ctrl+G |
| Statistics / ranging | Ctrl+A / Ctrl+T |
| Help / settings | Ctrl+H / Ctrl+O |

## Movement and camera

WASD samples the current camera orientation, combines the keys, then requests one of the server's eight tile directions. Turning the camera while holding a movement key steers the requested direction. The server still decides whether each movement is legal. Clicking a distant creature can approach it and start combat when you reach attack range; use care when selecting a hostile target.

## Magic controls

Hold Left Shift to open the spell ring. Hover a class and effect, use the displayed numbers, right-click to cycle recipient types, and scroll to change power. Choose the effect and release Shift before aiming. Releasing Shift without choosing dismisses the ring. The **Ring** button offers a mouse-operated alternative. Escape cancels targeting. Movement is suppressed while the ring is open; rebind controls if the shared Shift gestures do not suit your setup.

Alt+number activates a prepared spell shortcut. Its badges show the saved recipient type and power. See [Magic](Magic) before casting.

## Windows

Drag title bars to move windows. Inventory and ground bags scale from their lower-right grip; chat and party panels resize and retain their layout. [Interface and settings](Interface-and-Settings) covers display preferences.

## Source references

- [godot-client/README.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/godot-client/README.md)
- [godot-client/src/app/main.gd](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/godot-client/src/app/main.gd)
- [docs/magic-tutorial/implementation.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/docs/magic-tutorial/implementation.md)

---

[Wiki home](Home) · [Project identity](Project-Identity)
