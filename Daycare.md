The Daycare is where you can place two Pokémon together and breed them to create eggs. You're able to place Pokémon inside the Daycare through the [Action Menu](Action_Menu) from either your [Party](Party) or the [Pokémon Box](Pokémon_Box).

# Breeding Mechanics

As long as two Pokémon that are compatible and can be bred remain inside the Daycare, then they will attempt to breed together and produce eggs.

The eggs that are produced will always be that of the dominant parent. The dominant parent is defined as the female parent, or any gender-neutral Pokémon that would be getting bred along with a [Ditto](Ditto).

An egg is attempted to be produced every tick (1000ms or 1 second).

# Breeding Formula

The formula is as follows:

```ts
BST = Total Base Stat value of Dominant Parent
Egg Chance = Chance of the 2 Pokémon breeding to produce an Egg
Chain Bonus = Poke Radar chain length
Egg Cycle = The Egg Cycle value of the Pokémon
Breed Karma = The value of breeding Karma

(((BST - Egg Chance - Chain Bonus - Egg Cycle) * Egg Cycle) - Breed Karma)

// 2 Pikachu breeding as an example
(((320 - 50 (considering compatibility level is 3) - 40 (if we have a Poke Radar chain of Pikachu at 45) - 10) * 10) - 0 (considering we just started breeding them))
// Value is 2200
```

The value is the odds of the first check. This check needs to first pass before an egg is checked to be generated. These odds are also shown as your Pokémon are breeding.

In the case of `Chain Bonus`, this only applies when the dominant Pokémon in a breed is the same Pokémon that you're chaining with the [Poké Radar](Poké_Radar). This caps out at a value of `40` as well and cannot exceed it.

In the case of `Breed Karma`, this is a value that starts at 0 and every tick that passes where an egg isn't checked to be generated, then it will increase by a weighted value. `Breed Karma` will reset once an egg successfully generates, or if you remove any Pokémon from the Daycare.

With how this works, you will always be eventually guaranteed an egg to be generated if you are unlucky enough.

```ts
Compatibility = Compatibility level of the 2 Pokémon being bred (0~4)
Random Int = Random RNG roll on this number, if it passes 2, otherwise value is 1
Weighted = Chosen random integer value (more likely, less likely)
Karma Bonus = Egg Karma at a max of a value of 100

Weighted(1, (1 + Compatibility + Chain Bonus + Karma Bonus) * Random Int(Egg Cycle))
```

In the case of `Egg Karma` it functions separately from `Breed Karma`. You gain `Egg Karma` when an egg fails to generate (after the first check is passed on a given tick and the egg is actually attempted to be generated). Unlike `Breed Karma`, `Egg Karma` does not reset, and it's currently a permanent value that always persists. There is also no limit to how much that you can have. However, 1 point of `Egg Karma` will be reduced upon successfully generating any given egg in the Daycare.

# Egg Chance
The compatibility of two Pokémon as well as the odds for an egg producing are similar to the mainline Pokémon games. Currently, it is as shown below:

| Species  | Original Trainer | Quote  | Chance for Egg |
| ------------- | ------------- | ------------- | ------------- |
| Same  | Different  | "The two seem to get along very well!" | 70% |
| Same  | Same  | "The two seem to get along."  | 50%  |
| Different  | Different  | "The two seem to get along."  | 50%  |
| Different  | Same | "The two don't really seem to like each other very much." | 20%  |
| <sub>Same gender,<br> or different Species,<br> or both genderless and neither are Ditto,<br> or both are Ditto</sup>| Different  | "The two prefer to play with other Pokémon more than with each other." | 0%  |

**Note:** Different OT Pokémon are not currently implemented and are not possible.