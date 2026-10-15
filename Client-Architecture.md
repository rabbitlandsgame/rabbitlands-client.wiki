# Client Architecture

> **Documentation baseline:** October 15, 2026.

The Godot client presents server-owned state through a native 3D world and UI. Keep input requests, received state, presentation, and saved preferences distinct when changing a feature.

## Repository map

| Location | Responsibility |
| --- | --- |
| `godot-client/src/app` | Main application composition and input coordination |
| `godot-client/src/network` | Framing, protocol handling, requests, and received state |
| `godot-client/src/ui` | Native windows, controls, and state presentation |
| `godot-client/src/camera` | View controls |
| `godot-client/data` | Catalogues, actors, animation mappings, and client definitions |
| `eloria-assets` | Runtime world packages, asset sources, and authoring/QA material |
| `godot-client/tests` | Focused protocol, UI, asset, and integration checks |

## Follow a state change

Trace a player input to its request, then the received response to application state and the window or actor that renders it. A click animation or optimistic UI selection must not award damage, inventory, knowledge, or progress on its own. Inspect an existing feature before adding a second request spelling or separate catalogue.

Settings have a unified window but retain stable saved keys. Player-authored notes, favourites, prepared spells, and panel positions are different from server-owned character progress. Preserve compatibility with existing user data.

## Review the rendered result

Use focused scenes for world and model inspection. A successful resource load is only one part of visual acceptance: inspect skeletons, materials, attachments, navigation, and map placement. Combat animation must remain aligned with the normal result events and interruption behaviour.

See [Networking](Client-Networking), [Assets and worlds](Client-Assets-and-Worlds), and [UI contributions](Client-UI-and-Controls).

## Source references

- [godot-client/README.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/godot-client/README.md)
- [docs/combat-presentation.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/docs/combat-presentation.md)

---

[Wiki home](Home) · [Project identity](Project-Identity)
