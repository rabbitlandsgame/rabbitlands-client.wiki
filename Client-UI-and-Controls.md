# Client UI and Controls Development

> **Documentation baseline:** October 15, 2026.

Build new UI on the existing request/state model and common window behaviour. A window should show current server permissions and data rather than infer authoritative rules from its own copy.

## Input and focus

Register actions through the current input settings so users can rebind them. Keyboard movement is suppressed by text entry, spell-ring interaction, and modal windows. Test a new shortcut while typing, with the map open, and after closing its panel. Camera-relative movement belongs to the current view, not the actor's last facing.

## Window behaviour

Keep title-bar dragging within the viewport and clear of the right rail. Use the existing scaling or resizing model for the kind of window: inventory and bags scale, while chat and party have their own resizable layouts. Preserve saved position, size, collapse state, and visibility where the current feature supports them.

Expose preferences through the appropriate Settings tab and keep existing keys compatible. Disabled controls should explain unavailable state through normal labels and server messages. A closed panel should not reopen merely because routine state arrives.

## Feature checks

Exercise empty, populated, restricted, disconnected, and resumed states. Inspect narrow and larger layouts. For quantity or monetary values, preserve the protocol's exact representation rather than relying on floating-point display values. Never put credential or raw-packet debugging into the player flow.

Player-facing instructions belong in [Interface and settings](Interface-and-Settings). The corresponding implementation reference is [Client architecture](Client-Architecture).

## Source references

- [godot-client/README.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/godot-client/README.md)

---

[Wiki home](Home) · [Project identity](Project-Identity)
