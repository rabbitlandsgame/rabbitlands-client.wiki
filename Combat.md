# Combat

> Updated December 21, 2026 · Creature pursuit, follow-up attacks and combat recovery

Combat combines targeting, distance, equipment, resources, and a decision about when to retreat. Movement, hits, damage, costs, and rewards are resolved by the server; an attack animation alone does not establish a successful hit.

## Prepare and engage

Inspect your equipped weapon, shield or other protection, health, food, and healing supplies. For a bow, check compatible ammunition. Select a creature deliberately: clicking a distant creature may walk you into range and begin fighting. Alt+A attacks the selected target.

Read health changes and combat feedback while you fight. A stronger-looking effect or larger creature in a gallery does not by itself establish the encounter's difficulty. Keep an escape route and avoid pulling additional creatures while you are learning.

![Combat from above: sword and shield versus Dire Wolf](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/combat-overhead-sword-rabbitlands-20261015.gif)

*Rabbit Lands development capture. Sword and shield versus Dire Wolf, normal-speed overhead capture. Prepared local encounter and boosted test character, October 15, 2026.*

**Check the approach.** Aggressive creatures can notice you while roaming, usually within eight tiles, outdoors and in dungeons. Ranged creatures can notice you at a different distance. This is when pursuit starts. Their striking distance stays the same.

If several creatures attack, a melee fighter or archer can continue against another reachable attacker after a kill. Watch your target before you move on. The shared XP bonus at the end of combat is smaller, so check the gains from the whole fight.

## Fight at range

Ranging needs an appropriate weapon, ammunition, and distance. Expect a creature to approach or retaliate. The Ranging window provides the relevant interface; switch equipment or retreat when the encounter changes rather than assuming a stationary firing demonstration is a complete tactic.

Magic adds [power and recipient selection](Magic). Confirm the spell's cost and scope before committing. A Burst needs a chosen area; a targeted bolt needs an eligible recipient.

![Combat from above: Fire Burst versus Mossback Boars](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/combat-overhead-fire-rabbitlands-20261015.gif)

*Rabbit Lands development capture. Power 1 Fire Burst versus Mossback Boars, using the corrected steady overhead camera. Prepared local encounter and boosted character, October 15, 2026.*

## Active techniques and status feedback

Use [Combat techniques](Combat-Techniques) for active melee, shield, support, and ranged moves. Four starters need no manual, and further moves require books, the appropriate skill, and equipment. Open Techniques with Ctrl+X or hold Z for its ring. Strikes and shots replace an ordinary attack; they do not bypass its combat round. Action points and cooldowns govern repeated use.

Positive and negative status icons appear above players and creatures. A stun interrupts actions, while a root stops movement without stopping attacks. Read the actual effect and remaining resources. Targeted [magic](Magic) now waits for a deliberate click, with optional repeat casting for hostile Target spells.

Use [Restore Ether](Magic#restore-ether-in-combat) when you can afford a pause in attacking. If a teammate is in trouble, [Heal Target](Magic#target-a-teammate) works from their party panel or name box. You can still heal while restoring ether.

## Retreat and recover

The invasion adventure teaches clicking reachable ground to attempt a flee, reaching refuge, and using a potion when health is missing. A retreat can fail under the ordinary combat rules. Read the result before treating the character as safe. Recover supplies and reassess before re-engaging. [Bandages and Focus Wraps](Recovery-and-Supplies) restore resources outside combat; combat interrupts them. Inspect [equipment condition](Individual-Equipment-and-Unique-Items) and repair before it reaches zero.

After a defeat, follow the server's recovery instructions and your quest's current state. [Gated gauntlets and trail roads](Gauntlets-and-Instances) have different death and return rules. Practice adventures have their own recovery rules; they should not be treated as a promise that public combat has no consequences.

## Read the examples

The GIFs use prepared encounters and boosted characters on a disposable local server. They demonstrate normal combat resolution and presentation, not beginner difficulty or natural spawns. [Gameplay examples](Gameplay-Gallery) also includes shoulder and side views arranged for filming; those views do not establish additional player camera modes.

## Targets and focus

On the [minimap](Interface-and-Settings#read-the-minimap), yellow means an ordinary creature. It can still be aggressive. Ordinary Amethyst Scorpions are smaller and passive. A giant boss encounter is a different fight. Use **Look** to check the creature’s actual strength.

Each combatant has one ordinary outgoing target and one ordinary attack clock, even when several opponents are engaged. Explicit spells, techniques and item effects keep their own rules. Switching your target does not cancel a creature's incoming retaliation.

Creatures retain a valid target until it leaves or a valid elevation changes focus. Substantial recent damage can draw focus; misses and small hits do not automatically steal it. **Provoke** fixes focus on its user for 20 creature rounds, 15 on a miniboss or 10 on a boss. Fleeing, death, disconnection or leaving the map ends it.

Player ranging has **no minimum distance**. Maximum range is **6 + floor(Ranging level / 10) tiles**, measured between body footprints. Firing in melee has its own accuracy/damage penalty. Alt+R range lock and Alt-click help prevent unintended walking.

A **Basic Quiver** provides unlimited ordinary bow ammunition; a **Basic Bolt Case** does the same for crossbows. Special ammunition and ordinary Arrow/Bolt stacks still run out. These basic containers add no special damage or accuracy.

## Source references

- [docs/combat-presentation.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/b7810dc0937c073a9e3a223dce14f4e3dda91f3f/docs/combat-presentation.md)
- [docs/invasion-tutorial/implementation.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/b7810dc0937c073a9e3a223dce14f4e3dda91f3f/docs/invasion-tutorial/implementation.md)

---

[Wiki home](Home) · [Project identity](Project-Identity)
