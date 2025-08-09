[Updated Aug 9, 2025]

Links are broken here!, since I'm working with Obsidian as my note stuff, it's not completely compatible with github
# Summary
---
TODO List
- [[Project MIA/MIA Implemented Changes#Hail]] - Needs some inter ammo rebalance testing, involving AoE, Single Target, and some interesting dynamics with ~~[(not yet)... will reveal at a later time]~~... Need to work the positional part though sigh...
- [[Project MIA/MIA Implemented Changes#Scorch]] - Fine tune values (make it good/not op), improve clarability (stats desc potentially “Significantly burns the closest units.” or something)
- [[Project MIA/MIA Implemented Changes#Arc]][[Project MIA/MIA Implemented Changes#Lancer]] - Coolant Buff, Power nerf, adjustments etc. Also need to have a partprogress where the activation timer makes the decal like grey or something.

### Mechanic Changes
---
#### Armor Multiplier
---
- Armor Weakness (Bullet Receives More Armor)
- Armor Piercing (Bullet Receives Less Armor)
- Anti-Armor (Bullet Deals More Damage Due to Armor)
[[Project MIA/MIA Implemented Changes#Implemented armorMultiplier (1)|Implemented armorMultiplier (1)]]

#### Turret Deposit Cooldown
---
- An additional 3 seconds of penalty is added to the timer when item dropping on any turret.
[[Project MIA/MIA Implemented Changes#Implemented turretDepositCooldown (1)|Implemented turretDepositCooldown (1)]]

#### Activation Time
---
- Added an activation timer that turrets will not fire until the timer has passed.
[[Project MIA/MIA Implemented Changes#Implemented activationTime for Turrets (1)|Implemented activationTime for Turrets (1)]]
### Turrets
---
#### Duo
---
- Graphite Ammo 
	- Reload Mult: 1x -> 0.8x
- Coolant Multiplier: 5x -> 10x
[[Project MIA/MIA Implemented Changes#Duo Changes (1)|Duo Changes (1)]]

[Affects:] 
- Salvo (Better Variant)
- Hail (Tempo)
- T1 Balancing
[Connections:]
- Scatter (Similar anti-air)

***Explanation:***
- Changes so far is making Graphite Ammo as manageable with how early you get it, and not overshadowing silicon as much
- Water boost is pretty much as you expect, make it actually good lol

***Caveats:***
- This may make duo slightly less relevant.
#### Scatter
---
- Scrap Ammo:
	- Reload Multiplier: 0.5 -> 0.7
	- Splash Damage: 22 * 1.5 -> 8 * 1.5
	- Splash Damage Radius: 24 -> 26
	- Range Change: 0 -> 32
- Lead Ammo:
	- Splash Damage: 27 * 1.5 -> 19 * 1.5
	- Splash Damage Radius: 15 -> 12
- Metaglass Ammo:
	- Reload Multiplier: 0.8 -> 0.25
	- Splash Damage: 30 * 1.5 -> 24 * 1.5
	- Splash Damage Radius: 20 -> 21
	- Frag Bullet:
		- Damage: 5 -> 8
[[Project MIA/MIA Implemented Changes#Scatter and Air Changes (1)|Scatter and Air Changes (1)]]
[[Project MIA/MIA Implemented Changes#Scatter and Air Changes (2)|Scatter and Air Changes (2)]]

[Affects:] 
- The entire T1-T3 air and nova sets.
[Connections:]
- Duo, Salvo (Similar anti-air)

***Explanation:***
With the commit history, this is intertwined with the air changes... to make it so that..
1. Vitality is consistent between Ground and Air so that...
2. Air targeting turret and dual targeting turrets have equal footing in DFD... well somewhat

The changes make it so that, 
1. Scrap > Lead in T1
2. Scrap is similar to Lead in T2
3. Lead maintains T1 and T2 performance
4. Scrap maintains T2 performance
5. Scrap has more coverage than Lead
6. Metaglass maintains T3 performance 

***Caveats:***
- Can potentially screw up unit v unit...
#### Scorch
---
- Pyratite Ammo: 
	- Range Change: 0 -> 16 (2 tiles)
	- Fx: 70 -> 86
[[Project MIA/MIA Implemented Changes#Scorch Changes (1)|Scorch Changes (1)]]

[Affects:] 
- T2 Balancing
- Spiroct
- Fuse (funnily enough, Fuse should be somewhat better than scorch)
[Connections:]
- Mending (It's main weakness is received damage... so.....)
- Arc (Similar close ranger, but not quite related due to lack of wiring/different dynamics)

***Explanation:***
- Currently, expand its use case (potential anti-crawler?)
- It is meant to be anti T2, as it is within range.

***Caveats:***
- It's already OP in survival, try to put this in consideration?
#### Hail
---
- Build Cost (+5 Silicon)
- Silicon Ammo:
	- Ammo Mult: 3x -> 2x
- Shoot Pattern: 0.2 velocityRnd, 2/9 offset
- Coolant Multiplier: 5x -> 10x
[[Project MIA/MIA Implemented Changes#Hail Changes (1)|Hail Changes (1)]] 

[Affects:] 
- T1-T2s
- Ripple (Direct Upgrade)
- Salvo (It's tita tech, monitor this.)
[Connections:]
- Duo (Tempo)

***Explanation:***
- Need to delay to give duo, and T1s breathing room. Also make Hail more variated to its ammo composition.

***Caveats:***
- It may be already expensive relative to duo, this may swing it if not careful.

#### Lancer
---
- Armor Multiplier: 1x -> 4x
- Activation Time: 0 -> 5.15 sec
[[Project MIA/MIA Implemented Changes#Implemented armorMultiplier (1)|Implemented armorMultiplier (1)]]
[[Project MIA/MIA Implemented Changes#Implemented activationTime for Turrets (1)|Implemented activationTime for Turrets (1)]]

[Affects:] 
- T1-T3 Ground
[Connections:]
- Arc

***Explanation:***
- Added Armor Multiplier as it has an insane 140 damage. If there is a desire to make armor impactful, this is the first step.
- Added a timer when placed to nerf reactivity directly.

***Caveats:***
- N/A

#### Arc
---
- Activation Time: 0 -> 2.8 sec
[[Project MIA/MIA Implemented Changes#Implemented activationTime for Turrets (1)|Implemented activationTime for Turrets (1)]]

[Affects:] 
- T1-T2 Ground
[Connections:]
- Lancer

***Explanation:***
- Added a timer when placed to nerf reactivity directly.

***Caveats:***
- N/A
#### Salvo
---
- Build Cost: 100 -> 80 Copper, 80 -> 60 Graphite
- Copper Ammo:
	- Damage: 11 -> 15
	- Ammo Mult: 2 -> 5
- Graphite Ammo:
	- Damage: 20 -> 24
	- Ammo Mult: 4 -> 3
	- Reload Mult: 1x -> 0.8x
- Pyratite Ammo:
	- Main Damage: 18 -> 25
	- Splash Damage: 12 -> 15
- Silicon Ammo:
	- Damage: 15 -> 20
	- Ammo Mult: 5 -> 3
- Thorium Ammo:
	- Damage: 29 -> 26
	- Pierce Armor: false -> true
[[Project MIA/MIA Implemented Changes#Salvo Changes (1)|Salvo Changes (1)]]

[Affects:] 
- T2, T3, potentially T4 or T5 is pushed.
- Scatter? (Involved on how it's anti air niche is gonna go)
[Connections:]
- Duo (lower variant)
- Hail (under tech)

***Explanation:***
- Titanium Tech and Higher Cost means Better performance than T1
- Some ammo differentiation, splash focused for pyra, thorium gains armor pierce to be good for high tech only, copper becomes the easy feed for immediate place responses... 
- Graphite gets to be the high damage niche, silicon as gen dps (pyra and thor also follow this)
- Cost reduc for dps/build-time ratio

***Caveats:***
- Power creep?
### Unit Production
---
#### Ground Factory
---
- Build Cost: 120 -> 70 Lead, 80 -> 0 Silicon
- Dagger:
	- Production Time: 15 -> 10
	- Production Cost: 10 -> 8 Silicon, 10 -> 5 Lead
- Crawler:
	- Production Time: 10 -> 15
- Power Cost: 1.2 -> 1 (72 -> 60 pu/s)
[[Project MIA/MIA Implemented Changes#Unit Factory Changes (1)|Unit Factory Changes (1)]]

[Affects:] 
- T1-Copper/Coal Tech ingeneral
[Connections:]
- T2 Recon

***Explanation:***
- Dagger needs to come in early. Crawler gets a counternerf due to the other stuff (it doesnt need more of a buff)

***Caveats:***
- There are other approaches (speed or health based), so you have some competition (Deal with me and see what you can do)
- Potentially Broken in Close range situations if done incorrectly? (Ironically anti-rush should solve this for PVP, same solution set for Health-Speed approaches)

#### Air Factory
---
- Build Cost: 60 -> 20 Copper, 70 -> 50 Lead, 0 -> 40 Silicon
[[Project MIA/MIA Implemented Changes#Unit Factory Changes (1)|Unit Factory Changes (1)]]

[Affects:] 
- Scatter
- General Air Balancing
[Connections:]
- T2 Recon

***Explanation:***
- Air comes in too quickly. so.... a cost nerf via silicon.

***Caveats:***
- This may not be enough...
#### Additive Reconstructor
---
- Production Cost: 40 -> 30 Silicon, 40 -> 30 Graphite 
[[Project MIA/MIA Implemented Changes#Unit Factory Changes (1)|Unit Factory Changes (1)]]

[Affects:] 
- Late Copper and Early Tita Tech Turrets
[Connections:]
- T1 Facs

***Explanation:***
- T2s are way too expensive... make it arrive earlier, (to strengthen analyze ore-req to relative power)

***Caveats:***
- Other than the ratio break (which actually helps lower facs if their ratios are broken, potentially making this a very soft break (works 100% after changes, not best form)), hmm... idk
### Units
---
#### Flare
---
- Health: 70 -> 35
[[Project MIA/MIA Implemented Changes#Scatter and Air Changes (1)|Scatter and Air Changes (1)]]

[Affects:] 
- Scatter, Duo, Salvo
[Connections:]
- Item Delivery

***Explanation:***
- Make its vitality match ground performance to make the air shooting parts of duo/salvo relevant.

***Caveats:***
- May ruin unit v unit.
#### Horizon
- Health: 340 -> 170
[[Project MIA/MIA Implemented Changes#Scatter and Air Changes (1)|Scatter and Air Changes (1)]]

[Affects:] 
- Scatter, Duo, Salvo
[Connections:]
- N/A

***Explanation:***
- Make its vitality match ground performance to make the air shooting parts of duo/salvo relevant.

***Caveats:***
- May ruin unit v unit.
#### Zenith
- Health: 700 -> 350
[[Project MIA/MIA Implemented Changes#Scatter and Air Changes (1)|Scatter and Air Changes (1)]]

[Affects:] 
- Scatter, Duo, Salvo
- Swarmer, Cyclone, Fuse
[Connections:]
- Item Delivery

***Explanation:***
- Make its vitality match ground performance, also its op as the later turrets they shoot both air and ground... so nerfed.

***Caveats:***
- May ruin unit v unit.

# Commits/Stashes
---
#### Duo Changes (1)
Duo
- Graphite Ammo Reload Mult: 1x -> 0.8x
- Coolant Multiplier: 5x -> 10x

#### Hail Changes (1)
Hail
- Build Cost (+5 Silicon)
- Silicon Ammo Mult: 3x -> 2x
- Shoot Pattern: 0.2 velocityRnd, 2/9 offset
- Coolant Multiplier: 5x -> 10x

#### Scorch Changes (1)
Scorch
- Pyratite Ammo: Range Change: 0 -> 16 (2 tiles)
	- Fx: 70 -> 86

#### Salvo Changes (1)
Salvo
- Build Cost: 100 -> 80 Copper, 80 -> 60 Graphite
- Copper Ammo:
	- Damage: 11 -> 15
	- Ammo Mult: 2 -> 5
- Graphite Ammo:
	- Damage: 20 -> 24
	- Ammo Mult: 4 -> 3
	- Reload Mult: 1x -> 0.8x
- Pyratite Ammo:
	- Main Damage: 18 -> 25
	- Splash Damage: 12 -> 15
- Silicon Ammo:
	- Damage: 15 -> 20
	- Ammo Mult: 5 -> 3
- Thorium Ammo:
	- Damage: 29 -> 26
	- Pierce Armor: false -> true

#### Unit Factory Changes (1)
Ground Factory
- Build Cost: 120 -> 70 Lead, 80 -> 0 Silicon
- Dagger:
	- Production Time: 15 -> 10
	- Production Cost: 10 -> 8 Silicon, 10 -> 5 Lead
- Crawler:
	- Production Time: 10 -> 15
- Power Cost: 1.2 -> 1 (72 -> 60 pu/s)
Air Factory
- Build Cost: 60 -> 20 Copper, 70 -> 50 Lead, 0 -> 40 Silicon
Additive Reconstructor
- Production Cost: 40 -> 30 Silicon, 40 -> 30 Graphite 

#### Scatter and Air Changes (1)
Scatter
- Scrap Ammo:
	- Reload Multiplier: 0.5 -> 0.7
	- Splash Damage: 22 * 1.5 -> 10 * 1.5
	- Splash Damage Radius: 24 -> 28
	- Range Change: 0 -> 24
- Lead Ammo:
	- Splash Damage: 27 * 1.5 -> 18 * 1.5
- Metaglass Ammo:
	- Reload Multiplier: 0.8 -> 0.5
	- Frag Bullet:
		- Damage: 5 -> 10
Flare
- Health: 70 -> 35
Horizon
- Health: 340 -> 170
Zenith
- Health: 700 -> 350

#### Scatter and Air Changes (2)
[Dependency]
[[Project MIA/MIA Implemented Changes#Scatter and Air Changes (1)|Scatter and Air Changes (1)]]
Scatter
- Scrap Ammo:
	- Splash Damage: 10 * 1.5 -> 8 * 1.5
	- Splash Damage Radius: 28 -> 26
	- Range Change: 24 -> 32
- Lead Ammo:
	- Splash Damage: 18 * 1.5 -> 19 * 1.5
	- Splash Radius: 15 -> 12
- Metaglass Ammo:
	- Reload Multiplier: 0.5 -> 0.25
	- Splash Damage: 30 * 1.5 -> 24 * 1.5
	- Splash Radius: 20 -> 21
	- Frag Bullet:
		- Damage: 10 -> 8

#### Implemented armorMultiplier (1)
Implemented armorMultuplier
- Armor Weakness (Bullet Receives More Armor)
- Armor Piercing (Bullet Receives Less Armor)
- Anti-Armor (Bullet Deals More Damage Due to Armor)
Lancer
- Armor Multiplier: 1x -> 4x

#### Implemented turretDepositCooldown (1)
Implemented turretDepositCooldown
- An additional 3 seconds of penalty is added to the timer when item dropping on any turret.

#### Implemented activationTime for Turrets (1)
Implemented activationTime for Turrets
- Added an activation timer that turrets will not fire until the timer has passed.
Lancer
- Activation Time: 0 -> 5.15 sec
Arc
- Activation Time: 0 -> 2.8 sec
