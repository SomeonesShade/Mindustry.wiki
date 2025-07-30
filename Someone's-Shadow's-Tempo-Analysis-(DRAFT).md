## Key Notation:
I'll be referring to the "tech" not "tier" of blocks. By default, the "tech" would correspond to the unlockability/feasibility of usage.

Any corrections would be done on a separate note and refer into here with a strikethrough then italicized? idk

The primary form of analysis would be Tempo Analysis.
For DFD Analysis (which is specialized at dealing with inter-turret balancing), see: (N/A for now)
## Section 1: General
---
### Main Dynamics: Unit - Turret

Turrets main advantage is severe DPS contribution relative to units on defense, and minimal ammunition costs. Any defense win (usually) is a severe economic advantage.

Units main advantage is that they win you the game. Usually its all or nothing strikes, with "one big wall" for single core (especially survival), while Multi-Core PvP, or Multi-Layer Attack, prefers endurance attacks or economical strikes. 

Certain Units and Turrets have severe strengths in this regard, causing imbalance.

Turrets main disadvantage is upfront cost and usually wiring if early on, which is dependent on the amount of "regions/chokepoints" to defend.
Units main disadvantage is large economical losses if an attack failed. 

Certain Units and Turrets lessen their weaknesses to this, making a potential problem point.

#### Additionals
>however a major difference is that turrets are typically built more based on the enemy than based on you, being more reactive (Jehosula)

#### Other Dynamics

- ***(Should)*** Watercooling Turrets could be a good offset for naval strength. (currently isn't)
- ***(Should)*** Pyratite and Blast, as non-eco materials, should be relatively asymptotic for survival... well blast is questionable. (currently isn't)
- Overdrive benefits turrets more than units, as an increase to turret defense can push the unapproachable limit (when DFD of an attack doesn't improve as the amount of units increase) or the effective range / win-condition much more out of reach for unit attacks.
### Investigations and Problems

\[TODO: NEED WORK ON ACCOUNTING FOR STAT BASED AFFECTS (INDIRECT)]
Under PvP conditions...

There is a resulting dynamic from the main dynamics above. (Based on discussion with RZ on Reactivity)
- The attacker's best interest is to only attack if it could be successful (by analyzing the opposition defense and eco upon arrival). 
- What placing defense means here, is it only acts as a form of deterrence, to make sure that the player wouldn't lose if an attack where to happen.

From this, the ideal unit - turret balance situation is that *the upfront cost of turrets must be more than the production cost of units*. 

We'll take a simple case study for air vs ground.
- Typically, air has more chokepoints than ground.
- Since upfront cost is proportional to the amount of chokepoints, if the cost per range is constant between ground and air defenses, air attacks will require more upfront cost.

From this, you would expect ground defenses to have more cost per range to compensate to make sure that air attacks don't remain dominant, or that air has to have at least more upfront cost in comparison to ground *(or the equal perspective like air defenses having less cost per range, or ground production costs being cheaper)*...

***Right?***
#### Problem: Severe Air and Ground Tempo Cost Discrepancy
As elucidated above, there is a severe discrepancy between on how *costly* the two main branches have. This is a problem as it makes one branch have a huge economic impact against opposition compared to the other.

The next sections would need to solve this problem in numerous ways.

Possible Solutions:
- (Turret) Ground Turret Cost Increase or Air Turret Cost Decrease 
	- (Via Production or Upfront Directly, Or Indirectly Via Unit Performance)
- (Unit) Air Unit Cost Increase or Ground Unit Cost Decrease (Production or Upfront)
	- (Via Production or Upfront Directly, Or Indirectly Via Unit Performance)

#### Problem: Build Speed, Reactivity, and Wall Spam
Reactivity is a large issue as it does diminish the upfront cost of turrets It's usually via item feeding, removing wiring cost, or straight up place and spam via arcs/lancer.

Wall Spam is a main issue has build speed can be excessively high. Allowing to deny heavily due to Copper and Lead availability, and eventually, Titanium/Thorium availability.

*Inspiration: Think of PVZ, wall spam can shut down lanes which is why certain zombies can insta-kill. see: [Creeps20: A masterclass to Wall Plants](https://youtu.be/pofCxnAEM5U?si=bTdeKibddiGvTvKZ)*

Possible Solutions:

*(Direct)*
- (Turret) Activation Time
- (General) Minimum Construction Time
- (Unit) Maximal Build Speed
- (Unit) Unit Based Placement Check

*(Indirect)*
- (Unit Specific) Mining Speed Nerfs
- (Unit Specific) General Build Speed Nerfs

## Section 2: Copper Tech Lock
---

Usual progression goes as follows...

Copper Drill, Lead Drill, Graphite/Silicon, and then Mono Prod, then Metaglass, then Pyra at the latest.
### A. Ground
#### Turrets
- Copper - Duo
(Coal Tech)
- Power - Arc
- Graphite - Hail/Scorch
#### Units
(Coal Tech)
- Silicon - T1 (Dagger, Crawler)
- (Mass) Silicon/Graphite - T2 (Mace, Atrax)

Meanwhile in Campaign

T1 at its earliest,
T2 somewhere at the Graphite/Silicon Stage

### Problems
#### Problem: Too Late
There is a discrepancy between the two states.
- T1 being delayed too late relative to the Campaign use. 
- By the time T1 would be viable (when at mass), Scorch/Hail/Arc can hard counter, now relying on T2 usage at minimum.

**Planned Solution: T1 would be made much more accessible by removing the silicon cost, making it easier to mass early on, and to delay the coal tech turrets slightly in terms of cost.**
#### Problem: Reactivity
Arc specifically (and later on at section 3 with lancer) able to bypass one of the essential disadvantages of turrets by being placed reactively... This specific turret needs some penalties

**Planned Solution: Arc requires activation time and/or minimum construction time to target reactivity specifically.**

#### Other Solutions 
*(Some Rediscovering Questions of Origin)*
- Arc specifically getting hefty power nerfs, in exchange for increased power via water cooling
- Alternative ammos getting rebalanced with each other...
### B. Air

