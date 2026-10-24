# Individual Equipment and Unique Items

> **Reviewed develop:** October 24, 2026. Use the matching client and server announced for your testing round.

Some equipment is tracked as an individual object. Two pieces can share a name and base stats while carrying different condition or saved effects. Ordinary ingredients, currency, food, and potions remain quantity stacks.

## Identity rarity and quality

| Term | Meaning |
| --- | --- |
| Object number | The identity of this particular tracked piece, displayed as Object #… when inspected. |
| Durability | Its remaining condition out of its maximum. Combat wear can reduce it. |
| Quality | A saved value displayed for this object. Read its actual stats and effects; a larger number alone does not establish a damage multiplier. |
| Rarity | An acquisition label such as Common, Uncommon, Rare, Epic, or Legendary. Available shops, recipes, and drop sources can affect it. It is separate from condition and object identity. |
| Saved effects | Properties carried by this object, when present. Their descriptions state their trigger, chance, and effect. |
| Named item | A definition or title shared by copies; a special name does not make a piece the only one on the server. |

An **item instance** means an individual object. A **combat instance** means a private encounter map. An item found in a gauntlet is not automatically globally unique or granted special effects.

## Inspect the piece you are using

Inspect it in inventory or equipment and read the Object number, durability, quality, and any listed effects. Creator or binding information appears when it exists. Compare the base stats with your equipped item, then check the individual condition and effects separately.

Tracked gear occupies separate inventory positions even when copies have the same name. The object's identity and properties follow it through equipment, storage, ground bags, direct trade, and Exchange listings and returns. Check the selected piece before handing it over, selling it, dropping it, or using it in a utility spell.

## Wear degradation and repair

Combat can wear equipment. At zero condition a piece may change into its configured degraded form, or break if it has no replacement. Repair before that point; repairing the current object does not upgrade a degraded definition back into its earlier form.

The current repair control is a chat command:

```text
#repair <inventory or equipment slot>
```

The numeric argument is an inventory or equipment slot, **not the Object number**. The command also accepts an exact tracked item name, such as `#repair Phoenix Helm`. If you own matching copies, the name form chooses the one with the lowest remaining condition. Use a slot when selecting a particular copy, and recheck it after moving items.

**Repair happens immediately when you have enough Gold Coins. There is no separate confirmation step.** With insufficient gold, the response quotes the required cost and leaves the item unchanged. Fully repaired objects are refused without payment. Inspect the result and remaining gold afterward.

## Triggered effects

Some individual pieces carry saved effects such as Emberstrike's bonus damage, Frostbind's paralysis, Siphoning's mana drain, Soulreave's health drain, Mindfire's mana burn, Renewal's healing, Second Wind's cooldown clear, or Stoneward's temporary defense. The item description states whether an effect can trigger on a landed hit or when its wearer is hit, together with that object's chance and strength.

The equipment effect named Second Wind is separate from the active [technique](Combat-Techniques) of the same name. A proc is a chance-based outcome, not an extra action you can guarantee by clicking.

**Randomized legendary effect pairs currently appear in staff-issued items and teaching examples. Ordinary drops and gauntlet caches do not automatically roll these pairs.** A Legendary rarity label alone does not promise them. Teaching pieces are issued to demonstrate a mechanic and do not establish a public acquisition route.

## Trade with the object in mind

Inspect the item and quantity through the normal transaction controls. For two matching names, compare the individual piece before accepting a direct trade or selecting an Exchange listing. Storage and resale preserve an existing piece's properties; they do not reroll it.

**The Worn Blade** and **Two Blades One Name** dispatches introduce repair and appraisal. Follow the current objective's exact issued object; substituting unrelated equipment can be refused.

## Current acquisition

Current develop disables acquisition of 65 equipment items whose required visuals are unavailable. Their retained names or an older saved piece do not establish present recipe, shop or drop availability. Use current stock and the refreshed [creature guide](Creature-Stats). Existing identities remain distinct.

The eight imported quiver appearances and ten distinct perk cape icons are current assets. Match a Basic Quiver to bows and Basic Bolt Case to crossbows for unlimited ordinary ammunition; special ammunition remains consumable. Mara Vell sells the perk capes on Landfall.

---

[Wiki home](Home) · [Inventory and storage](Inventory-and-Storage) · [Trading and the Exchange](Trading-and-the-Exchange)
