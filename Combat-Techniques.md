# Combat Techniques

> **Reviewed develop:** October 24, 2026. Use the matching client and server announced for your testing round.

Techniques give melee fighters and archers active choices alongside ordinary attacks. Rabbit Lands is classless: you can learn any technique whose skill and equipment requirements you meet. A technique manual unlocks a move; it does not supply the required skill, weapon, shield, or ammunition.

![The current Techniques tab with learned moves and the live Action pool](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/techniques-window-rabbitlands-20261018.png)

*October 18 native-client capture on a disposable local server. Prepared, boosted character with learned manuals; the Action pool and available moves come from the server.*

## Open and prepare techniques

Press **Ctrl+X** to open the Techniques tab of Spells and Techniques. Ctrl+S reopens that window on its last tab. Hold **Z** for the technique ring, or place techniques beside spells in the quick slots and use **Alt+number**. You can change these bindings in Settings → Controls. **Tab remains the map key.**

Heavy Blow, Measured Strike, Fighting Retreat and Provoke need no manual. Provoke is available from Defense 0. Fighting Retreat still requires Defense 5. Learn the other moves by reading their manuals. **Brannic** sells melee manuals and **Quartermaster Perrin Lock** sells ranging manuals. Check the technique's requirement and blocker text before buying a book.

A targeted creature technique uses your selected eligible creature, otherwise the creature you are fighting, otherwise waits for a creature click. Intercept is a party protection move: choose a party member or let it look for a nearby member. This differs from [targeted magic](Magic), which waits for a deliberate target click.

![The current Z technique ring over the game world](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/techniques-ring-rabbitlands-20261018.png)

*The native technique ring, captured October 18 with the same prepared character. Its label shows Z; Tab remains the map key.*

## Rounds and action points

A strike replaces your next melee swing; a shot replaces your next arrow. They share the ordinary combat round rather than creating a second stream of attacks. Instants act immediately. Brace and Riposte are stances: use one again to lower it; raising either lowers the other.

The Action meter shows the pool techniques spend. Its maximum is **Rationality × 20**, and active characters recover Rationality points once a minute. A strike or shot that misses uses its round and cooldown but spends no action points. Instants pay when they act; a Charge cancelled before arrival costs nothing. Riposte also spends points on its counterattacks.

Landed hits and dodges share a refund limit of two action points per combat round.

Cooldowns below are in combat rounds, normally two seconds each. Read the live countdown when deciding what is ready.

![Brace, Shield Bash and Heavy Blow in a live local fight](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/techniques-rabbitlands-20261018.gif)

*Ten seconds at normal gameplay speed: Brace, Shield Bash, and Heavy Blow against a prepared Dire Wolf. Ordinary server hit, stun, cooldown, damage, and Action-point rules apply. Boosted character and increased creature health for demonstration, October 18.* [Play or download the full-size silent clip](https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/techniques-rabbitlands-20261018.mp4).

## Technique catalogue

### Any weapon

| Technique | Needs | AP | Cooldown | Effect |
| --- | --- | --- | --- | --- |
| Heavy Blow (starter) | Attack 0; any weapon | 0 | 3 rounds | Your next swing hits harder, Might adding more, but is harder to land. |
| Measured Strike (starter) | Attack 0; any weapon | 0 | 3 rounds | Your next swing is much easier to land, Dexterity adding more, but does a quarter less damage. |
| Fighting Retreat (starter) | Defense 5; any weapon | 0 | 30 rounds | Your next flee in the following ten seconds cannot fail; Reaction holds the opening longer. |
| Charge | Attack 15; any weapon | 10 | 10 rounds | Close on a creature: you walk until it is within six tiles, then dash and strike on arrival, harder and surer than a swing. |
| Challenge | Defense 20; any weapon | 10 | 10 rounds | Creatures fighting party members within three tiles of you turn their blows on you for three rounds, longer with Charm. Does nothing alone. |
| Second Wind | Defense 30; any weapon | 25 | 30 rounds | Recover a tenth of your health plus your Toughness over three rounds. Only in a fight. |
| War Cry | Attack 40; any weapon | 20 | 30 rounds | You and party members within five tiles hit harder for thirty seconds, more with Charm. Does nothing alone. |
| Executioner's Stroke | Attack 50; any weapon | 20 | 8 rounds | A finisher: against a target under a quarter of its health your next swing does double damage, Might adding more. |
| Provoke | Defense 0; any equipment; no manual | 10 | 20 rounds | Redirect a fighting creature within three tiles and lock its focus for 20 creature rounds, 15 for a miniboss or 10 for a boss. Fleeing, death, disconnection or leaving the map ends the lock. |

### Shield

| Technique | Needs | AP | Cooldown | Effect |
| --- | --- | --- | --- | --- |
| Shield Bash | Defense 10; shield | 10 | 6 rounds | Your next swing is a light blow with the shield that stuns: a creature loses three rounds, a mini-boss two and a boss one. |
| Brace | Defense 25; shield | 5 | 2 rounds | A stance. While held you defend better (Toughness adds more), lose half as much for each extra opponent, a blow can do no damage at all, and you deal three tenths less. |
| Intercept | Defense 45; shield | 15 | 10 rounds | For three rounds, creature blows aimed at the party member you choose land on you while you stand within two tiles of them. |

### Two-handed

| Technique | Needs | AP | Cooldown | Effect |
| --- | --- | --- | --- | --- |
| Cleave | Attack 20; two-handed weapon | 10 | 4 rounds | Your next swing also hits every other creature fighting you within reach, each at reduced damage. |
| Sunder | Attack 35; two-hander, mace or hammer | 10 | 4 rounds | A landed blow strips a tenth of the target's armour for thirty seconds, stacking three times; Perception strips more. The whole party benefits. |

### One-handed

| Technique | Needs | AP | Cooldown | Effect |
| --- | --- | --- | --- | --- |
| Flurry | Attack 30; one-handed weapon | 15 | 5 rounds | Your next round is two quick blows at reduced damage, three with a weapon in each hand. |
| Hamstring | Attack 25; one-handed weapon | 10 | 6 rounds | A landed blow stops a creature taking a step for two rounds, so a shooter cannot back away and a runner cannot run. |
| Riposte | Defense 35; one-handed weapon | 5 | 2 rounds | A stance. Each blow you dodge is answered with a counter-swing, at most one a round, for two action points each. |
| Backstab | Attack 30; dagger | 10 | 4 rounds | With a dagger, from a target's side or back: your next swing is a guaranteed critical that ignores armour. |

### Spear

| Technique | Needs | AP | Cooldown | Effect |
| --- | --- | --- | --- | --- |
| Lunge | Attack 20; spear or polearm | 5 | 3 rounds | Strike a creature up to two tiles away before you close in, a little harder than a swing. |
| Keep at Bay | Defense 30; spear, polearm or staff | 10 | 6 rounds | A light blow that pushes the target back a tile; a creature short of a boss also loses its next round. |

### Ranged

| Technique | Needs | AP | Cooldown | Effect |
| --- | --- | --- | --- | --- |
| Aimed Shot | Ranging 10; bow and compatible ammunition | 5 | 4 rounds | Spend a moment aiming: your next shot is surer and two fifths harder. |
| Pinning Shot | Ranging 20; bow and compatible ammunition | 10 | 6 rounds | A shot that lands stops the creature taking a step for three rounds. |
| Volley | Ranging 30; bow and compatible ammunition | 15 | 6 rounds | Your next shot also strikes every creature beside the target, an arrow apiece. |
| Step Back | Ranging 15; bow and compatible ammunition | 10 | 15 rounds | Slip out of close combat with no flee roll, backing up to four tiles away from your attackers. |
| Mark Target | Ranging 25; bow and compatible ammunition | 10 | 10 rounds | A shot that lands marks the creature for thirty seconds: you and your party do a tenth more damage to it. |


## Choose a useful opening

- **Learning melee:** compare Heavy Blow's extra damage and reduced accuracy with Measured Strike's easier hit and reduced damage. Read actual hit results before choosing a favourite.
- **Shield protection:** Shield Bash interrupts a creature; Brace trades some damage for defense. Shield Bash stuns ordinary creatures for three of their rounds, mini-bosses for two, and bosses for one.
- **Party support:** Challenge redirects nearby creatures fighting your party; Intercept guards a nearby party member. War Cry strengthens nearby party members. These moves depend on the group and positioning; Challenge and War Cry do nothing alone.
- **Ranging:** bring a bow and compatible ammunition. Aimed Shot takes extra aim time; Pinning Shot limits movement; Volley spends an arrow for each affected creature. Step Back helps create space.
- **Retreat:** Fighting Retreat prepares a guaranteed next flee for a short window; follow it with the ground movement that attempts the flee. Read the result and use [field recovery](Recovery-and-Supplies) after combat ends.

Rooting a creature stops movement, not its attacks. A boss can resist displacement or receive a shorter control effect. A stance or visible status icon is not a promise that every incoming hit will miss.

These active attacks currently target creatures. The duel system applies Brace's defensive behavior, but does not resolve technique strikes as ordinary PvP attacks.

Continue with [Combat](Combat), [Magic](Magic), [Individual equipment](Individual-Equipment-and-Unique-Items), and [Gauntlets](Gauntlets-and-Instances).

## Creature focus

There are **25 techniques**, including four manual-free starters. Provoke locks ordinary creature focus; extra damage, Challenge, Intercept or another Provoke cannot steal that locked focus. A dedicated overhead icon shows the lock. The cooldown uses your combat rounds; its duration uses the creature's rounds. See [Combat](Combat#targets-and-focus).

---

[Wiki home](Home) · [Controls](Controls)
