# Mounts and Travel

> **Development gameplay:** October 18, 2026. Riding requires a matching client and a server that enables it.

The **Moor Pony** is a travel mount. The Landfall playtest profile grants it to authenticated characters and enables riding on published outdoor maps. Access follows your testing round's settings; creating a character on another server does not automatically enable mounts there.

![The current Moor Pony, rider, and mount controls on Landfall](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/mounts-riding-rabbitlands-20261018.png)

*October 18 native-client capture on Landfall, using a prepared, boosted character and the normal enabled outdoor mount settings on a disposable local server.*

## Call and ride

| Action | Default control |
| --- | --- |
| Call the pony | R while on foot |
| Cancel a call | R during the call |
| Dismount | R while mounted |
| Toggle gallop | Space while mounted |
| Walk or trot | Use your normal movement controls |

Calling takes **1.5 seconds** and can start and finish while you are moving. Combat, immobilization, death, and changing maps interrupt a call. You can rebind the controls in Settings → Controls or use the mount buttons beside your character banner.

Gallop spends endurance. When endurance runs out, the pony drops back to its ordinary pace. Endurance refills while you are not galloping; watch its meter before planning a long burst. Space has a different role on foot, where it recenters the camera.

![Calling the Moor Pony and travelling at ordinary and gallop gaits](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/mounts-rabbitlands-20261018.gif)

*About ten seconds at normal gameplay speed: call the pony, ride across the plaza, and switch to gallop. Scripted inputs use the ordinary server movement and mount handlers; the visible controls show R and Space. Prepared local character, October 18.* [Play or download the full-size silent clip](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/mounts-rabbitlands-20261018.mp4).

## Where riding works

The outdoor playtest includes Landfall and the other exterior isles, together with the published outdoor mainland maps. Interiors, underground areas, and private practice maps are excluded. A map transition dismounts you even if the next outdoor map also permits riding; call again after arriving.

Ordinary collision still applies. A pony does not let you cross water, climb an impassable slope, pass a wall, or bypass a gate. Nearby objects and narrow paths do not themselves block the call or force a dismount.

## Combat and interactions

You travel mounted and fight on foot. An attack click can approach a creature while mounted, then dismount at actual melee contact. Beginning ranged aim dismounts the shooter. Incoming combat or damage can also dismount you.

After combat has fully ended, the current live riding rules allow an immediate new call; there is no extra wait after a kill. An ongoing ranged volley still counts as combat. Gathering, crafting, sitting, service interactions, and ground-bag actions can dismount you too.

Ownership is saved, but reconnecting returns you on foot. Call the pony again when the map and your state allow it.

## Banner and button preferences

Open **Settings → Banners** to show or hide the mount banner, mount button, gallop button, gait/calling status, endurance, and key hints. Right-click your own character for character and mount banner submenus and a shortcut to those settings. Hiding character names and bars does not remove the mount controls' anchor.

If the call is unavailable, read its reason first: your round may not grant ownership, riding may be disabled, the map may be excluded, or combat may still be active. For a persistent incorrect refusal, report the build, map, displayed reason, and what you had just been doing.

Continue with [Landfall and the isles](Landfall-and-the-Isles), [Controls](Controls), [Combat](Combat), and [Recovery and supplies](Recovery-and-Supplies).

---

[Wiki home](Home) · [Interface and settings](Interface-and-Settings)
