# Stats explained

What every number on your character sheet (<kbd>C</kbd>) does, how they work together, and where the limits are.

## The four attributes

| Attribute | What it gives |
|---|---|
| **Strength** | Main attribute of Warden, Templar and Skylancer. |
| **Dexterity** | Main attribute of Nightblade, Ranger and Ashen Fist. |
| **Intelligence** | Main attribute of Arcanist and Gravecaller. |
| **Vitality** | 3 life per point, for everybody. |

Your **main attribute** gives 0.25 % damage per point. Every point of Strength also gives half a point of armour, every point of Dexterity a little dodge (0.012 %).

## How damage is worked out

A blow is worked out in this order. Knowing it helps you to see why some lines are worth more than others:

1. **Weapon damage** (plus "Damage" as a flat number), times the share the skill has, for example 280 %.
2. times (1 + main attribute × 0.25 %).
3. times (1 + all "+% Damage" and "+% of your element" **together**).
4. times (1 + damage to elites and bosses), if the target is one.
5. times critical damage, if the blow is critical.
6. times "x % more damage" from talents, sets and powers. Each of these multiplies on its own.

So three small things that multiply are often better than one big thing that only adds.

> **Example:** you already have +150 % damage. Another +20 % makes you only 8 % stronger. If you have 50 % critical chance and +100 % critical damage, another +20 % critical damage makes you 6.7 % stronger. With 75 % critical chance it would be 9.5 %.

## Critical hits

You start with 5 % critical chance and +50 % critical damage. Critical chance ends at 90 %. Every point above that becomes 2 % critical damage, so nothing is wasted.

## Protection

| Protection | Against | Limit |
|---|---|---|
| **Armour** | Physical damage, and elemental damage about 45 % as much | 85 % |
| **Resistances** | Elemental damage | 75 % |
| **Dodge** | Every blow (not poison, fire and bleeding that already sit on you) | 60 % |
| **Block** | Half of a blow, for those who have a shield or a skill for it | 75 % |
| **Damage taken** (−%) | Everything | 60–75 % |
| **Barrier** | Everything | none |

How they work together: first the enemy misses (dodge) or not. Then armour and resistances cut the blow, then block, then "damage taken". What is left goes to the barrier, and only the rest to your life.

> **Tip:** more of the same gets weaker the closer you are to the limit. Life is always good, and it makes every other protection better.

## Speed

You run 5.6 m per second. Movement speed adds up to 80 % more. Attack speed makes every skill faster, also spells. Cooldown reduction shortens the rest of skills, up to 60 %.

## All limits

| Property | Limit |
|---|---|
| Critical chance | 90 % (the rest becomes critical damage) |
| Resistances | 75 % (some items raise the limit) |
| Dodge, cooldown reduction, less damage from elites, less damage below half life | 60 % |
| Block, less physical damage, less elemental damage, less damage at all | 75 % |
| Skill cost reduction | 50 % |
| Movement speed | +80 % |
| Tenacity, area, duration | 150 % |
| Attack speed, shorter roll, Veilburst gain | 200 % |
| Chance to strike twice, bleed, stagger, explosion on kill | 100 % |

A property at its limit is worth nothing more. The game knows this too: such a line does not count in the comparison arrows any more.

## Which stat is worth how much?

For every specialisation, every job page has a table "What to look for on gear" with numbers: how many percent stronger or tougher one perfect roll makes you. An overview is on [Best builds](builds.md).
