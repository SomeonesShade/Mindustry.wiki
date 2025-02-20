# Plans

CLEAR EVERYTHING. It may be changed./page have a diff purpose

There may be significant changes after posting as I'm developing more ways to pinpoint issues and rethinking how changes would go.

While the intention for how the nerfs/buffs go would likely be the same, but the implementation is another story.

I feel like I have to set the standard now with ammo nerfs across the board as Tempo Analysis is now being developed... And how the unit vs turret setups would go...

**Thoughts:**
- I keep thinking on how to make successful defenses costly in the right way and how to make early breaches not too devastating for ground.
- Then into how could I make it into something devastating but limited?
- How would Air vs Ground Dynamics go? Scatter vs Salvo/Duo, Flares... Daggers...
- Ammo Efficiency?
- Eradication Survival, Normal PVP, and Eradication Attack. HowHowHowHow

There is a lot of thoughts and why I haven't made a lot of changes recently, since I need to set a foundation for how T3+ would go.

# Blocks

## Effect

### Mender:

**Changes:**  
```
-reload: 200 -> 300 (125 seconds to full heal)  
=phaseBoost: 4 -> 8 (silicon mender speed maintained)
```
**Notes:**  

Menders needed some form of nerf, and this was the start...
There were some motivations, like...
- trying to reduce the effectiveness of short-ranged turrets like scorch in survival,
- an increase to per attack costs of the defending side, 
- an overall increased chance for breaching,
- and as an incentive to silicon boost.

**TODO:**  

Reduce silicon consumption rate maybe?

### MendProjector:

**Changes:**  
```
-powerConsumption: 1.5 (90 pu/s) -> 2.5 (150 pu/s)
```
**Notes:**  

It needed the power nerf. I need to delay it as soon as possible and have worse heal/power setup than the small menders to at least make it effective at a later time.

## Turrets

### Duo:

**Changes:**  
```
+range: 110 (13.75) -> 154 (19.25)  
+ammo:  
   graphite:  
      damage: 18 -> 24  
      ammoMultiplier: 4 -> 5  
      *knockback: 0 -> 0.5  
   silicon:  
      damage: 12 -> 14  
      ammoMultiplier: 5 -> 6  
+coolantMultiplier: 5 -> 10 [120% -> 140% water boost]  
```
**Notes:**  

An increase to the range to make sure it at least barely out ranges dagger. Then buffed the alternate ammo to be in line with hail

**TODO:**

But... I've always wondered, is it too strong or... just right?  
It's complicated to think about this, and there is a high chance that there will be some significant changes to this.  
There was an option to buff duo range and nerf dagger range to prevent some kind of power creep. The question is that should I?  

It was always "is hail too strong, or is duo too weak?"
It's both, but how would the distribution between the two work?

### Scorch:
-cost:
   copper: 25 -> 50
   graphite: 22 -> 44
~ammo:
            coal:
                -ammoMultiplier: 3 -> 2
                +statusDuration: 60 * 4 -> 60 * 12
            pyratite:
                -ammoMultiplier: 6 -> 3
                +statusDuration: 60 * 10 -> 60 * 48
        +maxAmmo: 30 -> 60
    
    <scatter changes reverted>

### Hail:
        -cost:
            graphite: 17 -> 20
            *silicon: 0 -> 10
        -*ammoPerShot: 1 -> 2
        +coolantMultiplier: 5 -> 10 [120% -> 140% water boost]

### Lancer:
        -reload: 80 -> 120 (0.75 shot/sec -> 0.5 shot/sec)
        -scaledHealth: 280 -> 180 (1,120 to 720 hp)
        -*buildCostMultiplier: 1 -> 3
        -consumePower: 6 -> 24 (360 pu/s -> 1,440 pu/s)
        -ammo:
            power:
                damage: 140 -> 100
### Arc:
        -health: 260 -> 180
        -*buildCostMultiplier: 1 -> 4
        -consumePower: 3.3 -> 8 (198 pu/s -> 480 pu/s)

### Parallax:
        +range: 240 (30) -> 280 (35)

### Salvo:
        +cost:
            copper: 100 -> 80
            graphite: 80 -> 60
        +ammo:
            copper:
                damage: 11 -> 14
            graphite:
                damage: 20 -> 32
                ammoMultiplier: 4 -> 5
                *knockback: 0 -> 1
            pyratite:
                damage: 18 -> 25
                ammoMultiplier: 5 -> 6
                splashDamage: 12 -> 15
            silicon:
                damage: 15 -> 17
                ammoMultiplier: 5 -> 6
            thorium:
                *pierceArmor: false -> true

### Ripple: (doesn't include targeting/lifetime fix)
        ~cost:
            \*graphite: 135 -> 0
            *silicon: 0 -> 135
        +ammo:
            allAmmoTypes: (except silicon/plast)
                homingPower: 0 -> 0.002f
                homingRange: 0 -> 50
            #for plast:
                homingPower: 0 -> 0.0015f
                homingRange: 0 -> 50
            
        +reload: 60 -> 30 [2x firerate]
        +shots.shots: 4 -> 5

### DNF Spectre: (includes rangeChange)
        +ammo:
            graphite:
                knockback: 0.3 -> 2.5
                *rangeChange: 0 -> 220
            pyratite:
                *rangeChange: 0 -> 140

### Meltdown:
        consumePower: 17 -> 71 (1,020 pu/s -> 4,260 pu/s)

## Unit Production

### GroundFactory:
        +cost:
            \*silicon: 80 -> 0
            lead: 120 -> 70
        +consumePower: 1.2 -> 1 (72 pu/s -> 60 pu/s)

### AirFactory:
        ~cost:
            +copper: 60 -> 40
            +lead: 70 -> 50
            -*silicon: 0 -> 40
    
### AdditiveReconstuctor:
        +runningCosts:
            silicon: 40 -> 30    
            graphite: 40 -> 30    


# Units

## Ground Support

### Nova:
        repairFieldAbility: [4x buff (10 heal/sec)]
            healAmount: 10 -> 20
            healReload: 4 -> 2

### Pulsar:
        shieldRegenFieldAbility:
            shieldAmount: 40 -> 100


## Ground Legs

### Crawler:
        -damage: 90 -> 30 [30 damage dealt to units]
        -buildingDamageMultiplier: 1 -> 2 (90 -> 60 damage dealt to buildings)

## Core

### Alpha:
        -health: 150 -> 60
    
### Beta:
        -health: 170 -> 80
    
### Gamma:
        -health: 220 -> 130

