# Controls

> Updated December 21, 2026 · Chat, achievements and personal map marks

Inspect or change bindings in **Settings → Controls**. Typing and modal menus can suppress movement or camera keys; release text focus with Escape before diagnosing a binding.

| Action | Default control |
| --- | --- |
| Move; request running | W A S D; hold Shift |
| Turn character | Q / E |
| Rotate camera; raise or lower view | Left / Right; Up / Down |
| Mouse camera rotation; zoom | Hold mouse-wheel button and drag; scroll |
| Open chat on foot or toggle gallop while mounted | Space |
| Mount call, cancel or dismount | R |
| Full map; minimap | Tab; Alt+M |
| Open chat | T or Enter |
| Release typing focus | Escape |
| Session chat history | Backtick / tilde |
| Attack selected target; sit or stand | Alt+A; Alt+S |
| Range lock; stationary attack click | Alt+R; hold Alt while clicking |
| Inventory | Ctrl+I |
| Spells and Techniques, last tab | Ctrl+S |
| Techniques tab; technique ring | Ctrl+X; hold Z |
| Spell ring; prepared spell or technique | Hold Left Shift; Alt+number |
| Quick item positions 1–8 | 1–8 or Ctrl+1–8 |
| Mixing | Ctrl+M |
| Quest journal | Ctrl+G |
| Statistics; ranging | Ctrl+A; Ctrl+T |
| Exchange; storage preview | Ctrl+Shift+E; Ctrl+Shift+S |
| [Achievements and titles](Achievements-and-Titles) | Ctrl+Y |
| Leaderboards | Ctrl+Shift+L |
| Help; settings | Ctrl+H; Ctrl+O |

## Movement and camera

Movement requests eight tile directions and remains subject to server collision. Keyboard movement follows the current camera orientation. Clicking distant ground requests a route; clicking a creature can approach and engage it.

Camera arrows rotate and tilt around your player. Adjust keyboard camera speed in Settings → Camera, from 15–180 degrees per second (default 90). Camera keys pause while typing or navigating menus.

With a bow or crossbow equipped, **range lock** keeps ground clicks from walking you away while target clicks can still attack. The R status indicator shows the saved lock. Holding Alt temporarily selects the attack sword; missing a target does not turn that click into movement.

## Personal map marks

Stand beside something you’ll want to find again and type `#mark Sunleaf`. A green beacon and label appear in the world. On **Tab**, click the cross or its name to walk there, or hold **Shift** as you click to run.

**Right-click** a spot on the Tab map to add a name without travelling there. Right-click an existing mark to rename or remove it. Several spots can have the same name.

| Chat command | What it does on the current map |
| --- | --- |
| `#mark Sunleaf` | Name your current tile. |
| `#markpos 396 377 Fox hunt` | Place a mark at those coordinates. If you already have a mark with that name, move the closest match. |
| `#marks` | List your marks and their coordinates. |
| `#unmark` | Remove the nearest mark within two tiles. |
| `#unmark Sunleaf` | Remove the nearest mark named Sunleaf, even if it’s farther away. |

Marks are private. They stay in your local game settings after you sign out. Place them on the map where you want to use them. For example, use the Fox hunt coordinates on **Landfall** to reach the [field hunt rally point](Invasions-and-Events#field-hunts).

## Spell and technique rings

Hold Left Shift for the spell ring. Select an effect, release Shift, then choose a target when required. Right-click cycles recipient types and the wheel changes power. Releasing without selecting dismisses the ring. Escape cancels targeting. The shared Shift/run gesture can be rebound.

Hold Z for techniques. Alt+number uses a prepared spell or technique. Targeted spells wait for your click; techniques use their own targeting, action-point and cooldown rules. See [Magic](Magic) and [Combat techniques](Combat-Techniques).

## Windows and shortcuts

Drag title bars to move windows. Use the [HUD editor](Customizable-HUD) for interface components and [inventory editing](Inventory-and-Storage#choose-an-inventory-design) for backpack sections. **Untrack** hides a quest guide without losing progress; Track in Ctrl+G restores it.

The Exchange and Storage preview shortcuts open browsing, not permission to transact remotely. Use the current [service rules](Trading-and-the-Exchange#browse-prices-anywhere).


---

[Wiki home](Home) · [Gameplay updates](Gameplay-Updates) · [Reporting problems](Reporting-Problems)
