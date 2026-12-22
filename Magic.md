# Magic and Spellcasting

> Updated December 21, 2026 · Party targeting, Restore Ether and tactics. The example captures show the October client.

Magic combines a learned family, a recipient variant, a power choice, and the resources needed for that cast. The spellbook contains **32 families and 89 variants**; use the [family directory](Spell-Families) to find healing, protection, attacks, control, travel, and utility.

## Learn and inspect

Every character starts knowing **Heal, Fire Bolt, and Restore Ether**. On Landfall, buy further spell tomes from **Ennis Calloway** at **Calloway’s Books**. Visit **Ilka Tarn** at **The True Note** for reagents and focuses. Research takes time. Knowing a family still leaves the Magic-level and nexus requirements of the selected variant in force.

Open **Spells & Techniques** with **Ctrl+S**, select **Magic**, then choose a family and recipient. Check the required skill, Nexus, power and cost. Choose **Preview** to watch the animation without spending anything. **Pause** and **Replay** let you check individual movements.

## Potency and supplies

Eligible spells no longer fizzle at random. Average potency reaches 100% at the recommended Magic level and 200% at twice that level. Selected power, attributes and the target’s defenses still affect the result. Check the unlock level and requirements before casting.

A Power 1 bolt against one target keeps its full damage. Higher powers still hit harder, but each step above Power 1 takes three percentage points off the damage you’d get from straight multiplication. A direct Burst also loses 5% per additional target, up to 30%. For example, a Power 1 Fire Burst hitting three creatures deals 90% of its rolled damage to each before individual defenses.

**Casts now** counts casts you can afford with both your current ether and materials. **Supplies** counts the casts your materials would cover at the selected power. If the numbers differ, you may need more ether. Check **[Inventory → Pouch](Inventory-and-Storage#pouch-and-gold)** for your reagents.

![The October Magic tab showing Fire Burst and its selected-power quote](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/magic-spellbook-rabbitlands-20261018.png)

*October 18 native-client capture on a disposable local server with a prepared, boosted character. The Magic and Techniques tabs share a window. The Fire Burst preview illustrates the effect without casting it.*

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

**When casting manually, click your target to confirm.** A selected or faced creature is not automatically used. Burst and location spells wait for ground selection, while utility spells open their relevant selection workflow. **Escape cancels targeting.** Invalid targets and refused casts do not pay spell costs.

Movement is suppressed while a ring is open. Left Shift also participates in running controls; change the binding in Controls if the shared gesture does not suit your setup.

## Target a teammate

Choose a friendly spell’s **Target** version, then click your teammate’s **portrait, name or bars in the party panel**. They still need to be on your map, in range and eligible for the spell. Press **Escape** to cancel.

With **Heal Target**, you can also click the player’s visible name box in the world. If an ally has just fallen, click their name box or anywhere along their prone body while they can still be revived. Once their death is final, Heal Target can no longer bring them back.

## Restore Ether in combat

You can cast **Restore Ether** during a fight. It costs materials, uses no ether and restores a share every second. Higher power increases both the amount and the duration. The total recovery is spread over the channel, so a small cast may give more on some seconds than others.

**The caster’s attacks pause.** If you restore a teammate’s ether, they can keep fighting. You can still heal and take damage. Getting hit won’t interrupt the channel. Even if the recipient fills their bar early, the channel keeps running. When it ends, your attacks can resume if you still have a valid target.

For recovery between fights, you can also pack [Focus Wraps](Recovery-and-Supplies).

## Combat tactics

Choose **Spells & Techniques → Tactics**. For your own character, put an emergency heal above a general attack. The first enabled rule that meets its conditions and can run takes priority. Save the plan and press **Start** to enable it for the current session and map. **Esc** pauses it. A saved plan starts paused after you reconnect.

For support, pick the **nearest teammate**, the teammate with the **most creatures engaged**, or **my opponent’s target**. These choices exclude you. The second needs a teammate fighting at least one creature. For example, a heal rule can favor a party member surrounded by enemies.

Party leaders can also edit gauntlet companions’ plans. **Companion item rules draw from the leader’s inventory.** Check potion and food rules before you start. [Tactics guide](https://github.com/rabbitlandsgame/rabbitlands-client/blob/e340fe42b66e9995d87fbc5604b68f7f29e7cb88/docs/combat-tactics.md)

## Repeat an attack spell

Repeat casting is **off by default**. Enable it under **Settings → Gameplay**, or use `#autocast on` and `#autocast off`.

With it enabled, deliberately cast a hostile **Target** spell on a creature. The server repeats that spell at the same power against the same target each combat round. Every repeat checks eligibility and pays the ordinary successful-cast costs. This does not repeat Self, Allies, Burst, healing, or travel spells.

The status line identifies a repeating spell. **Escape**, walking, attacking, starting ranging, or casting something else stops it. A dead, unavailable, or out-of-range target, a refused cast, death, a map transfer, or logout also ends it. Turning the setting off stops an active repeat. Watch ether and materials while it runs.

## Practise useful outcomes

Start with a useful Self Heal while health is missing, then practise Fire Bolt against an appropriate creature using a deliberate target click. Confirm the recipient and actual result before moving on to Burst or party support.

Read positive and negative status icons above actors, together with effect messages and resource changes. A visible animation or buff icon alone does not establish damage, healing, or complete protection.

![Repeat casting Fire Bolt, followed by an aimed Fire Burst](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/magic-rabbitlands-20261018.gif)

*Ten seconds at normal gameplay speed: Power 1 Fire Bolt repeats against a deliberately chosen Dire Wolf, then an aimed Power 2 Fire Burst replaces it. Captured October 18 on a disposable local server; boosted character, prepared encounter, and increased creature health. The server resolves real targets, ether and reagent costs, damage, and repeat cancellation. This is a demonstration rather than beginner encounter balance.* [Play or download the full-size silent clip](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/magic-rabbitlands-20261018.mp4).

Nash’s [Learn and experiment line](Tutorial-Quest-Lines) teaches costs and status effects. Optional practice covers scopes, focuses, concealment and travel. [The Borrowed Sky](The-Borrowed-Sky) remains a focused practice adventure with its own borrowed setup.

## Mounted casting

Ranged attacks and spells can remain mounted on enabled maps; actual melee dismounts. Choose targets and pay ordinary costs as usual. See [mount rules](Mounts-and-Travel#maps-and-combat) and [creature focus](Combat#targets-and-focus).

---

[Wiki home](Home) · [Spell families](Spell-Families) · [Combat techniques](Combat-Techniques)
