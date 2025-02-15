## Metodology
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
___
## Terminology:
### General

#### Tempo / Pacing
* Refers to the general progression and speed of a game, on how players maximize the time given for strategic benefit.

#### Actions Per Minute (APM)
* From the PvP community, a general measurement on the attention a player can give at any moment.

### Unit-Turret

#### Overrange
* Refers to interactions where a given actor (turret/unit) cannot engage due to being smaller than the effective range of another actor.
* Examples include Corvus (v146) "overranging" Spectre. 

#### Item Damage / DamagePerItem
*damage\*ammoMultiplier/ammoPerShot*
* General measurement of how much damage a singular item of a given type can deal.

#### Vitality 
*hp\*speed, hp\*tiles/sec*
* A general measure of the survivability of a unit
* Divide it by the defensive dps to calculate the tiles a unit can travel

#### Distance from Defense (DFD) 
*tiles* `[DefenseRange - GroupVitality/TotalDefenseDPS]`
* The distance where a group of units died, a general measurement that takes into account the effect of range with dps

#### Maximal Defense Damage (MDD)
* Tied to turret range, refers to the maximum damage of a full defense (all turrets placed) can deal to a singular unit with a DFD of 0 tiles.

### Economical

#### Yield
*output/sec (ips, i/s; lu/s; pu/s; etc.)*
* The general output of a building
* Applies to drills, pumps, factories, power-generators, etc.
___