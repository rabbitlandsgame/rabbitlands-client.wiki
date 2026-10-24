# Magic and Spellcasting

> **Reviewed develop:** October 24, 2026. Use the matching client and server announced for your testing round.

Magic combines a learned family, a recipient variant, a power choice, and the resources needed for that cast. The spellbook contains **32 families and 89 variants**; use the [family directory](Spell-Families) to find healing, protection, attacks, control, travel, and utility.

## Learn and inspect

Every character starts knowing **Heal, Fire Bolt, and Restore Ether**. Learn the other families by reading their tomes from Tome Keepers, including **Tessa on Landfall**. Research takes time. Knowing a family still leaves the Magic-level and nexus requirements of the selected variant in force.

Open **Spells and Techniques / Ctrl+S**, select Magic, and choose a family and recipient. Read the description, required skill and nexus, selected power, ether, and materials. Its animated preview illustrates the effect; it does not spend resources or resolve a cast.

![The current Magic tab showing Fire Burst and its selected-power quote](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/magic-spellbook-rabbitlands-20261018.png)

*October 18 native-client capture on a disposable local server with a prepared, boosted character. The Magic and Techniques tabs share the current window. The Fire Burst preview illustrates the effect without casting it.*

## Choose recipient and power

| Scope | What you choose |
| --- | --- |
| Self | Your own character |
| Target | One eligible actor, selected by your deliberate click |
| Allies | Eligible party or guild recipients around you |
| Burst | A centre and its surrounding area |
| Location | A legal point, such as a Blink landing |
| Inventory or destination | An actual item and quantity, or a configured travel arrival |

Power changes the effect's strength or duration and can change its costs. A different recipient can also change materials and requirements. Check the actual selected-power quote; the Power 1 catalogue quantities do not fully describe a larger investment.

A paid anchor is part of some casts. Where supported, a matching charged focus can substitute for it. Check the selected spell and the focus's remaining charges rather than treating a focus as a universal replacement for materials.

## Cast with the ring or quick slots

Hold **Left Shift** for the spell ring. Browse a class and family, right-click for recipient types, and scroll for power. Choose the effect and release Shift, then aim if required. Releasing Shift without a selection dismisses the ring. The Ring button and spellbook offer alternatives, and Settings → Controls lets you rebind the held key.

Save a spell, recipient, and power in a quick slot and use **Alt+number** to prepare it. Its corner badges retain the recipient and power. Techniques can occupy those slots too; their costs are action points rather than ether.

**Targeted spells always wait for your own target click.** A selected or faced creature is not automatically used. Burst and location spells wait for ground selection, while utility spells open their relevant selection workflow. **Escape cancels targeting.** Invalid targets and refused casts do not pay spell costs.

Movement is suppressed while a ring is open. Left Shift also participates in running controls; change the binding in Controls if the shared gesture does not suit your setup.

## Repeat an attack spell

Repeat casting is **off by default**. Enable it under **Settings → Gameplay**, or use `#autocast on` and `#autocast off`.

With it enabled, deliberately cast a hostile **Target** spell on a creature. The server repeats that spell at the same power against the same target each combat round. Every repeat checks eligibility and pays the ordinary successful-cast costs. This does not repeat Self, Allies, Burst, healing, or travel spells.

The status line identifies a repeating spell. **Escape**, walking, attacking, starting ranging, or casting something else stops it. A dead, unavailable, or out-of-range target, a refused cast, death, a map transfer, or logout also ends it. Turning the setting off stops an active repeat. Watch ether and materials while it runs.

## Practise useful outcomes

Start with a useful Self Heal while health is missing, then practise Fire Bolt against an appropriate creature using a deliberate target click. Confirm the recipient and actual result before moving on to Burst or party support.

**Restore Ether is a channel.** It costs materials and time, occupies its channel, and ends on combat or health loss. It is not an instant combat refill or a free experience loop. [Focus Wraps](Recovery-and-Supplies) offer another form of recovery outside combat.

Read positive and negative status icons above actors, together with effect messages and resource changes. A visible animation or buff icon alone does not establish damage, healing, or complete protection.

![Repeat casting Fire Bolt, followed by an aimed Fire Burst](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/magic-rabbitlands-20261018.gif)

*Ten seconds at normal gameplay speed: Power 1 Fire Bolt repeats against a deliberately chosen Dire Wolf, then an aimed Power 2 Fire Burst replaces it. Captured October 18 on a disposable local server; boosted character, prepared encounter, and increased creature health. The server resolves real targets, ether and reagent costs, damage, and repeat cancellation. This is a demonstration rather than beginner encounter balance.* [Play or download the full-size silent clip](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/magic-rabbitlands-20261018.mp4).

Nash's [Learn and experiment dispatches](Tutorial-Quest-Lines) teach costs, scopes, statuses, focuses, concealment, and travel in the ordinary world. [The Borrowed Sky](The-Borrowed-Sky) remains a focused practice adventure with its own borrowed setup.

## Mounted casting

Ranged attacks and spells can remain mounted on enabled maps; actual melee dismounts. Choose targets and pay ordinary costs as usual. See [mount rules](Mounts-and-Travel#maps-and-combat) and [creature focus](Combat#targets-and-focus).

---

[Wiki home](Home) · [Spell families](Spell-Families) · [Combat techniques](Combat-Techniques)
