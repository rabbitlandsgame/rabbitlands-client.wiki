# Customizable HUD

**Development update — October 22, 2026.** These changes are on the client’s `develop` branch. Use the build announced for your testing round; this guide does not announce a new installer or public server.

Rabbit Lands has five starting designs and space for **five custom HUD designs**. **Classic**, formerly option 1, is the default for new installations built from this version. The old legacy HUD choice is retired. Existing modern layouts keep their saved adjustments.

## Five starting designs

![Five Rabbit Lands HUD designs](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/hud-presets-rabbitlands-20261022.png)

*Actual client controls in the local Landfall sandbox, with sample resources, chat, objectives and party members. These are interface demonstrations, not public-server or combat footage. Click the screenshots below for the full-size views.*

| Design | Previous option | Starting layout | Full screenshot |
| --- | --- | --- | --- |
| **Classic** | 1 | Narrow right rail, matching spell and item columns, skill statistics, a large brass clock and compass, and a connected bottom toolbar | [Classic](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/hud-classic-rabbitlands-20261022.png) |
| **Compact** | 2 | Bottom resource strip and quick access, a round brass minimap, and a player/party arrangement with side statistics hidden | [Compact](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/hud-compact-rabbitlands-20261022.png) |
| **Modular** | 3 | Stacked horizontal quick bars, a compact resource block, objectives, and separate player/target information | [Modular](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/hud-modular-rabbitlands-20261022.png) |
| **Adventure** | 4 | A centered resource circle with curved meters, spells and items attached on either side, XP below, and food/load meters in the corners | [Adventure](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/hud-adventure-rabbitlands-20261022.png) |
| **Minimal** | 5 | A restrained floating layout with fewer panels and a ribbon compass | [Minimal](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/hud-minimal-rabbitlands-20261022.png) |

## Start editing

1. Open **Settings** with **Ctrl+O** or the Options icon, then choose **HUD**.
2. Pick a starting design and choose **Edit HUD…**.
3. Click a HUD component, or choose it in the component list. Hidden components are labeled **hidden** and can be enabled from the same controls.
4. Use **Layout**, **Look**, **Options**, and **Dock** to change that component. The summary shows whether it is visible and what it is docked to.
5. Choose **Done & save** to keep the session. **Cancel** discards the session’s edits, including new or deleted custom designs.

Drag the editor by its title, or choose **Move aside**, if it covers the part you want to edit. Its options scroll independently on smaller screens.

## Watch Classic being rebuilt into Adventure

![Manually editing Classic into an Adventure-style HUD](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/hud-editor-classic-to-adventure-rabbitlands-20261022.gif)

*A real client editor walkthrough, played at 2× speed. It starts with Classic and changes individual components; it never switches to the Adventure preset. The captions are presentation annotations. The scene uses offline sample state and a stationary world view.*

The walkthrough hides the right rail, reduces the resource strip to XP, centers it, adds the resource circle and its curved meters, rotates and docks the quick bars, adds corner meters, adjusts the menu icons and minimap, brings in the party roster, arranges chat, and saves **My Adventure** as a custom design.

You can use the Adventure preset directly for its factory arrangement, or use this editing process to build your own variation.

## Move, resize and dock

- Drag a component to move it. Connected components move as a group; **Alt-drag** detaches one component.
- Drag a side handle to resize width or height independently. A corner changes both. The resource circle stays round.
- Quick bars and menu icons can reflow to fit their new shape. You can also enter **Rows**, **Columns**, visible slot count, width and height.
- **Snap edges** controls docking and resize alignment. Cyan guides identify matching edges during resizing. Hold **Shift** to bypass snapping.
- **Grid** shows alignment lines and the screen center. It is a visual guide; snapping uses actual window and screen edges.
- In **Dock**, choose a target, edge, spacing and alignment. **Stretch** matches the connected edge; **Dock to screen** pins a part to a side or corner.
- After clicking a HUD part, use the **arrow keys** for one-pixel moves, or **Shift+arrows** for ten-pixel moves.

## Change the appearance

Each component has its own appearance controls. You can change background and border colors, their opacity, border design, and whether either is shown. Connected framed components share their background and outside border.

The resource circle supports a selectable center resource and **four curved meters on each side**. Choose health, Ether/mana, food, action, mount stamina or load for each position. Curves have individual colors, thickness, angles and distance from the circle. Circle borders include plain, laurel, runic and crystal designs.

Resource meters support visibility, ordering, colors, labels, values and matching resource icons. Menu icons can be enabled individually. Spell/item bars have separate slot counts, orientation, spacing, border and icon-opacity settings.

The minimap can be round or square, with a matching circular or rectangular frame. Its options include map name, all directions or north only, a north arrow instead of “N,” direction distance, and framed labels. Compass options include round and ribbon views, plus a choice of transparent or filled corners. The game clock supports its dial, digital time, or both.

## Save and recover designs

- Enter a name and choose **Save as new** to prepare a separate custom design. The counter shows how many of the five slots are used.
- Select a custom design, edit it or change its name, and choose **Update** to replace that saved copy.
- **Delete custom** frees a slot. Built-in designs cannot be deleted.
- **Done & save** commits the collection and layout. Cancel restores the collection from before you opened the editor.
- **Undo / Redo** reverses experiments. Keyboard shortcuts are **Ctrl+Z**, **Ctrl+Y** or **Ctrl+Shift+Z** while editing outside a text field.
- **Reset part** restores only the selected component, or just the selected curve, using its built-in appearance. **Restore default** restores the whole selected built-in design. Undo or Cancel can recover either reset.

Saved designs are local to this client profile. Older profiles with more than five custom designs retain the excess entries in their local configuration; the editor exposes five slots and prioritizes the previously selected design.

## Gameplay controls still work

The conversation and System feeds remain available across designs, including the option to combine them. **T**, or your rebound chat key, opens chat even if the selected layout hides it. Drafts and recipients are retained.

Click either compass style to print your coordinates locally. **Shift+click** shares them to the active chat destination. **Ctrl+click** retains the active numeric-channel shortcut. Editing the HUD does not send coordinates.

You can move the minimap during gameplay by dragging its visible round rim or square edge. Its position is remembered; zoom and right-click controls remain available. Escape does not close the party roster.

[Interface and settings](Interface-and-Settings) · [Controls](Controls) · [Wiki home](Home) · [Rabbit Lands](https://rabbitlandsgame.com)

## Source and verification

[Client implementation](https://github.com/rabbitlandsgame/rabbitlands-client/commit/04cb0678b88de7d993ff84891cbb44e60ced3620) · [Editor usability review](https://github.com/rabbitlandsgame/rabbitlands-client/blob/b7810dc0937c073a9e3a223dce14f4e3dda91f3f/docs/design/hud-modernization-2026-10-21/editor-audit-2026-10-22.md). The default, custom-slot, editor, chat/compass, gameplay minimap drag, alignment and manual rebuild checks passed.

## Inventory has its own designs

The October 24 [inventory designer](Inventory-and-Storage#choose-an-inventory-design) saves independently of the main HUD. Its Unified compact default and five custom slots do not replace Classic or the five main HUD custom slots.
