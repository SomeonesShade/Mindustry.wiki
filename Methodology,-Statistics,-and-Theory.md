## Methodology
A lot of the analysis I make are mostly comparative. 
* What's are the better options?
* What should the minimum performance of a turret be? (a content's floor) or its at most performance? (a content's ceiling).

As an example...   
Graphite ripples should be better than graphite hails under the same space and against the same units.  
Zeniths (v146) are too strong compared to the rest of the T3 by having one of the highest vitality metrics, and by being able to deal more economical cost and damage, under similar costing defenses and same unit sizes.  
Steam Generators are better than Combustion Generation in Power-Efficiency by providing more power yield per coal.

Niches are created from these comparisons and their metrics.  
From tech level, stats, or cost, Metrics and Qualitative Aspects give a given piece of content its use.

The main goal of balancing is to make content usable, as in by making choices matter at certain scenarios.  
The main goal of game design is to make the game **fun**, this supersedes any balancing if in conflict.

### Serpulo Methodology:
Current Approach is to Make PVP Production Tempo match Eradication Wave Tempo,
Try to match campaign research progression similar enough,
Try not affect campaign maps as much as possible.
Make Titanium Tech for Units via Pulsar's Shielding to differentiate Copper Tier and Titanium Tier.

Axioms:
One Dagger shouldn't outrange One Duo
Alternate Ammunition should be given usage
The differences between air and ground defenses should be only by cost in the earlygame

___
## Terminology:
### General

#### Tempo / Pacing
* Refers to the general progression and speed of a game, on how players maximize the time given for strategic benefit.

#### Actions Per Minute (APM)
* From the community, a general measurement on the attention a player can give at any moment.

#### Accelerated
* Descriptor for game modes or conditions where Tempo is high, and APM matters so much more.
* Examples Include: PvP, Eradication Campaign for Sector Capture, Low Timer Survival/Attack

#### Expansionist
* Descriptor for game modes or conditions where space isn't a large restriction.
* Examples Include: HexPvP

#### Restricted
* Descriptor for game modes or conditions where space is limited.
* Examples Include: Optimization of Captured Sectors, Attack under Tech Lock

#### Tech
* Refers to the content accessible at a given stage.

#### Tier
* Refers to the current raw resource accessible, usually drilled or pumped.
* Usually for raw resources that unlocks a major part of the tech tree, although can be extended to any raw resource.

#### Tech Lock
* Refers to when a map or game mode restricts access to certain parts of the tech tree for pacing control, map balancing, or as a gimmick.
* Usually by affecting resource accessibility or directly by banning blocks.


### Unit-Turret (Familiar Background Terms)

#### Damage
#### Health
#### Armor
#### Rate of Fire (RoF)
#### Damage Per Second (DPS)
#### Range


### Unit-Turret

#### Time To Kill (TTK)
* From the community, refers to the amount of time a specific unit lives under a given defense or defending actor.  
*"Serpulo has a much lower TTK compared to Erekir due to Erekir having higher hp values and low turret dps."*

#### Overrange
* Refers to interactions where a given actor (turret/unit) cannot engage due to being smaller than the effective range of another actor.  
*"Corvus (v146) currently overranges Spectre by having more range than it."* 

#### Item Damage / DamagePerItem
*damage/item* `[damage*ammoMultiplier/ammoPerShot]`
* General measurement of how much damage a singular item of a given type can deal.

#### Vitality 
*hp\*speed, hp\*tiles/sec* `[unitHP*speed(code)*8]`
* A general measure of the survivability of a unit
* Divide it by the defensive dps to calculate the tiles a unit can travel

#### Distance from Defense (DFD) 
*tiles* `[DefenseRange - GroupVitality/TotalDefenseDPS]`
* The distance where a group of units died, a general measurement that takes into account the effect of range with dps.

#### Maximal Defense Damage (MDD)
* Tied to turret range, refers to the maximum damage of a full defense (all turrets placed) can deal to a singular unit with a DFD of 0 tiles.

### Economical

#### Yield
*output/sec (ips, i/s; lu/s; pu/s; etc.)*
* The general output of a building
* Applies to drills, pumps, factories, power-generators, etc.

#### Ramper
* A descriptor of a building that has low initial cost (usually item cost), but high consumption rates.

#### Scaler
* A descriptor of a building that has high initial cost, but low consumption rates. 
___