# Combat

> **Documentation baseline:** October 18, 2026.

Combat combines targeting, distance, equipment, resources, and a decision about when to retreat. Movement, hits, damage, costs, and rewards are resolved by the server; an attack animation alone does not establish a successful hit.

## Prepare and engage

Inspect your equipped weapon, shield or other protection, health, food, and healing supplies. For a bow, check compatible ammunition. Select a creature deliberately: clicking a distant creature may walk you into range and begin fighting. Alt+A attacks the selected target.

Read health changes and combat feedback while you fight. A stronger-looking effect or larger creature in a gallery does not by itself establish the encounter's difficulty. Keep an escape route and avoid pulling additional creatures while you are learning.

![Combat from above: sword and shield versus Dire Wolf](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/combat-overhead-sword-rabbitlands-20261015.gif)

*Rabbit Lands development capture. Sword and shield versus Dire Wolf, normal-speed overhead capture. Prepared local encounter and boosted test character, October 15, 2026.*

## Fight at range

Ranging needs an appropriate weapon, ammunition, and distance. Expect a creature to approach or retaliate. The Ranging window provides the relevant interface; switch equipment or retreat when the encounter changes rather than assuming a stationary firing demonstration is a complete tactic.

Magic adds [power and recipient selection](Magic). Confirm the spell's cost and scope before committing. A Burst needs a chosen area; a targeted bolt needs an eligible recipient.

![Combat from above: Fire Burst versus Mossback Boars](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/combat-overhead-fire-rabbitlands-20261015.gif)

*Rabbit Lands development capture. Power 1 Fire Burst versus Mossback Boars, using the corrected steady overhead camera. Prepared local encounter and boosted character, October 15, 2026.*

## Active techniques and status feedback

Use [Combat techniques](Combat-Techniques) for active melee, shield, support, and ranged moves. Three starters need no manual, and further moves require books, the appropriate skill, and equipment. Open Techniques with Ctrl+X or hold Z for its ring. Strikes and shots replace an ordinary attack; they do not bypass its combat round. Action points and cooldowns govern repeated use.

Positive and negative status icons appear above players and creatures. A stun interrupts actions, while a root stops movement without stopping attacks. Read the actual effect and remaining resources. Targeted [magic](Magic) now waits for a deliberate click, with optional repeat casting for hostile Target spells.

## Retreat and recover

The invasion adventure teaches clicking reachable ground to attempt a flee, reaching refuge, and using a potion when health is missing. A retreat can fail under the ordinary combat rules. Read the result before treating the character as safe. Recover supplies and reassess before re-engaging. [Bandages and Focus Wraps](Recovery-and-Supplies) restore resources outside combat; combat interrupts them. Inspect [equipment condition](Individual-Equipment-and-Unique-Items) and repair before it reaches zero.

After a defeat, follow the server's recovery instructions and your quest's current state. [Gated gauntlets and trail roads](Gauntlets-and-Instances) have different death and return rules. Practice adventures have their own recovery rules; they should not be treated as a promise that public combat has no consequences.

## Read the examples

The GIFs use prepared encounters and boosted characters on a disposable local server. They demonstrate normal combat resolution and presentation, not beginner difficulty or natural spawns. [Gameplay examples](Gameplay-Gallery) also includes shoulder and side views arranged for filming; those views do not establish additional player camera modes.

## Source references

- [docs/combat-presentation.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/008e44941cecbf7a64516361bcb43cc593e7ae9a/docs/combat-presentation.md)
- [docs/invasion-tutorial/implementation.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/008e44941cecbf7a64516361bcb43cc593e7ae9a/docs/invasion-tutorial/implementation.md)

---

[Wiki home](Home) · [Project identity](Project-Identity)
