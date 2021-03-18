## Updated Base Stats

Following are the Pokemon that received updated base stats in each generation. Note that updating base stats to a certain generation will include all changes that happened in previous generations as well (for example: if you update to generation 7, you will also receive the updates that happened in generation 6).

### Generation 6

* **Butterfree**
    * Special Attack 80 -> 90
* **Beedrill**
    * Attack 80 -> 90
* **Pidgeot**
    * Speed 91 -> 101
* **Pikachu**
    * Defense 30 -> 40
    * Special Defense 40 -> 50
* **Raichu**
    * Speed 100 -> 110
* **Nidoqueen**
    * Attack 82 -> 92
* **Nidoking**
    * Attack 92 -> 102
* **Clefable**
    * Special Attack 85 -> 95
* **Wigglytuff**
    * Special Attack 75 -> 85
* **Vileplume**
    * Special Attack 100 -> 110
* **Poliwrath**
    * Attack 85 -> 95
* **Alakazam**
    * Special Defense 85 -> 95
* **Victreebel**
    * Special Defense 60 -> 70
* **Golem**
    * Attack 110 -> 120
* **Ampharos**
    * Defense 75 -> 85
* **Bellossom**
    * Defense 85 -> 95
* **Azumarill**
    * Special Attack 50 -> 60
* **Jumpluff**
    * Special Defense 85 -> 95
* **Beautifly**
    * Special Attack 90 -> 100
* **Exploud**
    * Special Defense 63 -> 73
* **Staraptor**
    * Special Defense 50 -> 60
* **Roserade**
    * Defense 55 -> 65
* **Stoutland**
    * Attack 100 -> 110
* **Unfezant**
    * Attack 105 -> 115
* **Gigalith**
    * Special Defense 70 -> 80
* **Seismitoad**
    * Attack 85 -> 95
* **Leavanny**
    * Special Defense 70 -> 80
* **Scolipede**
    * Attack 90 -> 100
* **Krookodile**
    * Defense 70 -> 80

### Generation 7

* **Arbok**
    * Attack 85 -> 95
* **Dugtrio**
    * Attack 80 -> 100
* **Mega Alakazam**
    * Special Defense 95 -> 105
* **Farfetch'd**
    * Attack 65 -> 90
* **Dodrio**
    * Speed 100 -> 110
* **Electrode**
    * Speed 140 -> 150
* **Exeggutor**
    * Special Defense 65 -> 75
* **Noctowl**
    * Special Attack 76 -> 86
* **Ariados**
    * Special Defense 60 -> 70
* **Qwilfish**
    * Defense 75 -> 85
* **Magcargo**
    * HP 50 -> 60
    * Special Attack 80 -> 90
* **Corsola**
    * HP 55 -> 65
    * Defense 85 -> 95
    * Special Defense 85 -> 95
* **Mantine**
    * HP 65 -> 85
* **Swellow**
    * Special Attack 50 -> 75
* **Pelipper**
    * Special Attack 85 -> 95
* **Masquerain**
    * Special Attack 80 -> 100
    * Speed 60 -> 80
* **Delcatty**
    * Speed 70 -> 90
* **Volbeat**
    * Defense 55 -> 75
    * Special Defense 75 -> 85
* **Illumise**
    * Defense 55 -> 75
    * Special Defense 75 -> 85
* **Lunatone**
    * HP 70 -> 90
* **Solrock**
    * HP 70 -> 90
* **Chimecho**
    * HP 65 -> 75
    * Defense 70 -> 80
    * Special Defense 80 -> 90
* **Woobat**
    * HP 55 -> 65
* **Crustle**
    * Attack 95 -> 105
* **Beartic**
    * Attack 110 -> 130
* **Cryogonal**
    * HP 70 -> 80
    * Defense 30 -> 50

### Generation 8

* **Aegislash**
    * Defense 150 -> 140
    * Special Defense 150 -> 140
* **Aegislash-B**
    * Attack 150 -> 140
    * Special Attack 150 -> 140

## Similar Strength

When using "Similar Strength" settings for things like evolutions, Trainer Pokemon and Wild Pokemon, replacements are picked in the following way:

1. Start with the initial viable pool of Pokemon. What this pool includes is dependent on the situation; for example, if randomizing evolutions with the "Same Typing" setting, it would be every Pokemon with the same EXP Curve as the base Pokemon (always applies when randomizing evolutions), sharing at least one type with the base Pokemon (applies when using the "Same Typing" setting). As such, the pool can be quite limited to begin with, depending on settings.
2. From the pool, add every Pokemon that is within a 10% BST range from the original Pokemon to the "potential replacements" pool.
3. If less than three candidates have been found, expand the range by 5 percentage points and add every Pokemon within the new range to the "potential replacements" pool. Repeat this step until **one of the following** is true: at least three potential replacements have been found, **or** the range has been expanded at least three times and at least one potential replacement has been found.
4. Pick a replacement at random from the "potential replacements" pool.

The end result of this is that replacements _typically_ will be within a 10% BST range of the original Pokemon, but it may vary if the initial pool is too limited.

In addition to the above process, a few other things are also taken into consideration:
* When randomizing evolutions, duplicate evolutions (i.e. having more than one Pokemon evolve into the same Pokemon) are attempted to be avoided, by placing them in a separate "emergency replacements" pool. If no potential replacement is found after the range has been expanded twice, evolutions can be picked from the "emergency replacements" pool, allowing for duplicate evolutions.
* When randomizing Trainer Pokemon with the "Even Distribution" setting, Pokemon that have been chosen fewer times than average are attempted to be picked from the "potential replacements" pool.
* When randomizing Static Pokemon with the "Limit Main-Game Legendaries" setting, the initial BST range for [the affected Pokemon](https://github.com/Ajarmar/universal-pokemon-randomizer-zx/wiki/Static-Pokemon#limit-main-game-legendaries) is 20% instead of 10% and only expands downwards.

---

Following is an example to illustrate the process:

We are picking a replacement evolution for Abra in a Generation 5 game. Abra's original evolution, Kadabra, has 400 BST. We are using the setting that standardizes EXP curves, and the "Same Typing" setting for evolutions.

We start by looking for Psychic-type Pokemon in the 360-440 BST range. This yields the following Pokemon:
```
Lunatone (440)
Solrock (440)
Chimecho (425)
Swoobat (425)
Metang (420)
Medicham (410)
Wobbuffet (405)
Gothorita (390)
Duosion (370)
```

However, let's say that all of these except for Gothorita and Duosion already have been picked as evolutions for other Pokemon. As such, Gothorita and Duosion are added to the "potential replacements" pool and the rest are added to the "emergency replacements" pool.

Since we don't have three potential replacements yet, the range is expanded by 5 percentage points and is now 340-460. This yields the following Pokemon:
```
Mr. Mime (460)
Jynx (455)
Girafarig (455)
```

Let's say none of these have been picked as evolutions yet. They are all added to the "potential replacements" pool. At this point, we have found at least three potential replacements, so we will stop looking. Our final pool that we will pick from is:

```
Mr. Mime (460)
Jynx (455)
Girafarig (455)
Gothorita (390)
Duosion (370)
```

The replacement is chosen at random from this pool; it ends up being Jynx. Congratulations! It's a high roll.