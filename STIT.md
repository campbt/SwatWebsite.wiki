# Classes

## General

### Experience

**Earning XP**
Every time a unit is killed or an objective is completed, a base XP value is given to every officer independently. This value is multiplied against all multipliers affecting the unit (including things like game difficulty, player count, XP bonus affects like Mental Clarity, Flower Child mentats, or Swift list...etc). Dead officers generally gain no experience. All enemies have different base XP values. A common zombie has a base of 1.

**Experience Requirement**
The XP requirement per level is generally XP{Level} = XP{Level-1} + Max(1000, (Increment{Level-1} + 200)). With the increment per level being increased by 200 each level. Ex:
```
5: 5,000
6: 6,200 (5,000 + 1,200)
7: 7,600 (6,200 + 1,400)
```

**Epic Levels**
Epic levels may follow the same XP requirements, but your *rate* is dramatically reduced. All XP earned will be multiplied by this value.
```
XP Rate
Level | Normal | Swift Learner
50    | 0.20   | 0.3846
51    | 0.17   | 0.3269
52    | 0.14   | 0.2692
53    | 0.11   | 0.2115
54    | 0.08   | 0.1538
```

**Experience Rate By Difficulty**
Each difficulty has a base rate all XP is multiplied by. This is mostly to account for the difference in the number of enemies encountered.
```
Difficulty | XP Rate
Normal     | 2.90
Hard       | 1.50
Insane     | 0.92
Nightmare  | 0.598
Extinction | 0.506
Survival   | 1.10
Defense    | 0.70
```

**Experience Rate By Player Count**
The number of players in the game slightly affects the rate. Solo will earn roughly 25% more XP than a 9 man.
```
-------|  1 |  2 |  3 |  4 |  5 |  6 |  7 |    8 |  9
XP Rate| 50 | 49 | 47 | 45 | 43 | 42 | 41 | 40.5 | 40
```

**Experience Rate Bonuses**
Psychologist Passive, Mental Clarity, Flower Child mentats, Swift Learner, and Cybernet all boost a player's XP rate. If a unit has multiple of these bonuses, they are *added* together before being multiplied against the other rates.

**Experience Rate Penalties**
Epic Levels, Resurrection Sickness, Concussion Injury, and Drug Overdose will decrease the XP rate by a percentage. If a unit has multiple of these penalties, they are all *multiplied* against the rate. So, a unit with concussion and resurrection sickness is earning 25% * 70% = 17.5% of earned XP.

**Swift Learn Objective Bonus XP**
Swift learners gain bonus XP after objectives are completed. This experience is *divided* amongst all current swift learners, and all XP modifiers are disabled (including death, so the XP is awarded even if dead or in a room that has XP disabled). Exact values earned are in the objectives section of the STIT.

### Stats

**Level Up Stat Bonuses**
Many classes can earn fractional values per level. All values are *rounded down* for their actual effects. So, a Maverick with 102.79 int at level 9 would be considered at 102 int for the purposes of item usability.

**Max Attack Speed**
All units are capped at +400% attack speed from their base attack rate.

**Min/Max Move Speed**
All units are capped at 522 move speed regardless of their bonuses. 
Minimum move speed is slightly trickier. Dota 2 ordinarily sets a minimum move speed of 100 for all units, but this can be reduced using special abilities. In SWAT, many abilities were customized to use this property to allow stacking move speed penalties below 100. Stacking penalties are linear, but there is a formula that reduces the total penalty.

The formula for normal units is:
```lua
if moveSpeedMultiplier > -0.7 then
    -- No change unless the penalty exceeds -70% ms
	finalPenalty = moveSpeedMultiplier
else
	finalPenalty = -((0.3-moveSpeedMultiplier)^(0.5)-0.3)
end
```

The formula for boss and power armor units is:
```lua
if moveSpeedMultiplier > -0.5 then
    -- No change unless the penalty exceeds -50% ms
	finalPenalty = moveSpeedMultiplier
else
	finalPenalty = -((0.5-moveSpeedMultiplier)^(0.5)-0.5)
end
```

Ex: 
If a unit received *one* -30% ms penalty, then its ms would be 30% less. 
If a unit received *two* -30% ms penalty, then its ms would be 60% (30% + 30%) less. 
If a unit received *three* -30% ms penalty, then its ms would be 79.5% less. 
```lua
moveSpeedMultiplier = -0.9 -- (-0.3 - 0.3 - 0.3)
finalPenalty = -((0.3-(-0.9))^(0.5)-0.3) -- -0.795
```

### Death

**Resurrection Sickness**
Resurrection sickness is applied to units after they are revived. Its duration and penalty are based on the armor type of the unit. The Medic's Nano Injection is the only skill that can remove this effect. All XP earned is multiplied by 0.25. A Cyborg with the Goliath modification is considered to have Heavy+, but the Shield Capacitor item will not increase armor type on death because it is dropped.

```
Armor Type | Duration | Move Speed | Attack Speed | Revive Energy
 Light     |  20s     |  -8%       | -45%         | 980
 Medium    |  60s     | -10%       | -65%         | 672
 Heavy     | 120s     | -13%       | -85%         | 448
 Heavy+    | 150s     | -16%       | -90%         | 448
```

**Armor Penalty**
In Nightmare and Extinction, an officer death also gives an armor break penalty. This is permanent until a "Repair Armor" item is bought from the lab. This penalty can stack up to 6 times, and each repair armor item only removes a single stack. The total number of stacks is capped to lower based on the day (Day 1: 1, Day 2: 3). If a Watchman, breaks their armor from the Partner skill, this day caps are ignored.
```
Stacks |  Max Health | Move Speed | Attack Speed
   1   |     -10     |    -1%     |    -5%
   2   |     -20     |    -3%     |   -10%
   3   |     -30     |    -5%     |   -25%
   4   |     -40     |    -8%     |   -45%
   5   |     -50     |   -12%     |   -65%
   6   |     -60     |   -16%     |   -95%
```

### Injuries

**Injury Chance**

The formula for injury is:
```
Random(0, 119 + survivalistBonus) < ((damage / 85.0) + difficultyModifier)^2
```

Damage
Injury chance is based on the damage taken *ignoring nanites reduction* but taking into account armor reductions. 
Hits while in critical health (<167 hp) have damage multiplied by 3 for the purposes of injury calculations.
Hits under 45 damage will never give an injury.

```
Difficulty | Difficulty Modifier
Normal     | 0.4
Hard       | 0.6
Insane     | 0.9
Nightmare  | 1.1
Extinction | 1.25
Survival   | 1.0
Defense    | 1.0
```

Survivalist Bonus:
SurvivalistBonus is 680 if the officer has the Survivalist trait.

If the roll succeeds, then the unit is given one of the 3 random injuries (equal chance). If an injury is already applied, its duration is reset. If the unit is a robodog, it will always receive the Servo injury.

**Severe Injuries**
On Nightmare and Extinction, if the roll succeeds, and the unit already has the base injury, it is upgraded to a "Severe" injury. The effect of severe injuries is identical to the base one, but severe injuries can only be removed by a Medic.

**Open Wounds**

The formula for open wounds is:
```
Random(1 - (12 * openWoundStacks), 219) < ((damage / 85.0) + difficultyModifier)^2
```

So, the chance to get more open wound stacks on a hit is increased if you already have open wounds. The number of open wounds added is based on the units Strength stat. (Drugs strength bonuses are only worth 25% their bonus, though). More strength means reduced stacks.

## Cyborg

**Epic Bonus**
Gains 2 Str, 1 Agi, 1 Int, and +50 max hp per epic level

**Forcefield**
Forcefield has a cost per second. The cost is based on the duration the skill has been active for + a penalty value that is permanent and increases for each cast of the skill, as well as each tick.

The initial cost to cast it is 120 e.

The tick will be
```
50 * penalty - 7      (14e on first cast)
```

The formula for the cost per second is:
```
previousCost + (1 + floor(tickCount / 8)) * penalty
```

Penalty value:
```
Start            : 0.42
Increase per cast: 0.05 - 0.08          (based on game duration, later has less penalty)
Increase per tick: 0.01 every 5-8 ticks (based on game duration, later has less penalty)
```


## Demolitions

**Epic Bonus**
Gains 8% *base* damage increase per epic level

**LAD Bonus**
Each basic attack from the LAD causes an explosion at the impact sight. This deals 5/10/15 explosion damage (based on LAD Mk) in a 155 radius.

**Nuke Penalty**
After a nuke, the fallout will increase via this formula:
```
newFallout = ((1 + fallout) * 2)
```

Nuking a rad causes two penalties:
+ The fallout amount will increase by
  ```
  newFallout = (max(2, radsKill) - 1) * radsKilled
  ```
  + Regardless of the number of rads killed, in 3-30 seconds, more will spawn based on the current fallout value
    ```
    radsToSpawn = Rand(1, 1 + max(0, floor(fallout / 5)))
    ```

## Heavy Ordnance

**Epic Bonus**
Minidroids gain +1 armor and +1 nanite level per epic level

## Maverick

**Epic Bonus**
Gains +1 skill points per epic level

## Medic

**Epic Bonus**
+1 level to Adrenaline per epic level.
```
 Hero Level | 1  | 51 | 52 | 53 | 54 | 55 | 
 Cooldown   | 60 | 56 | 52 | 48 | 44 | 40 | 
 ```

**Assault Rifle**
Medics have a special assault rifle. It has reduced splash damage multipliers (100%, 45%, 25%) instead of (100%, 65%, 45%), but it deals +50% total damage to power armor units, (+100% damage if the medic has the Weaponry specialization)

**Adrenaline Rush**
While a unit is adrenalined, the duration of the buff can be extended if enough enemies are killed. 
This kill check is global, so the owner of the buff does not need to be the killer.
The kill check begins at the last 6 seconds of the buff. If at least 12 units are killed in those 5 seconds, the adrenaline duration is increased by 10 seconds and the check begins again for another 5 seconds. 
Each check requires 33% more kills than the previous, so the second check requires 18 kills, the third 24...etc. All checks are over 5 seconds starting right when the last one ended.
Once a check fails, the remaining duration of the adrenaline will proceed like normal, but no more rushing can happen.

## Psychologist

**Rank Bonus**
The psychologist gains +3% experience per rank, up to +30% experience.

**Epic Bonus**
+1 level to Mind Rot per epic level.
```
 Hero Level  | 1   | 10  | 20  | 51  | 52  | 53  | 54  | 55  | 
 Cooldown    | 30  | 25  | 20  | 19  | 18  | 17  | 16  | 15  |
 Radius      | 300 | 300 | 300 | 312 | 325 | 336 | 348 | 360 |
 ```
 
**Focii Self Penalty**
Applying any focii (Mental Clarity, Confidence, and Motivation) to the caster will incur a 20% penalty.
Ex: If confidence is level 16, it gives +160% attack speed to the focused unit. If the focused unit is the Psychologist casting it, then the bonus is +128% (80%)

**Focii Synergy**
Only one focii (Mental Clarity, Confidence, and Motivation) can be applied at a time. But, each level in the focii that are not applied still apply 40% of their bonus to the target.
Ex: If confidence is level 16, it gives +160% attack speed to the focused unit. If the focused unit instead has Motivation, then it would have +64% attack speed (40% of the true bonus), in addition to the Motivation buff. This synergy bonus is reduced by 20% if applied to the Psychologist casting it, like the normal self penalty.

**Mind Rot**
Mind rot has the following effects:
+ Permanently reduces armor by 1-3 (based on psychologist level)
+ Permanently adds a -2 hps debuff (this is pure damage)
+ Temporarily reduces move speed by -33% (-15% on minibosses)
+ Temporarily forces the unit to move in a random direction (specifically, randomly told to move to a corner or midpoint of an edge of the map)

The duration of the temporary effects is based on intelligence:
Intelligence from 100-150 is weight at 1. 150-200 is worth 60%, and 200+ is worth 20%
The final duration is: ```weightedInt / 150 * 38.25```

Ex: 
150 int would be worth 50, so a duration of 12.6s
210 int would be worth 50 + .6 x 50 + .2 x 10 = 82, so a duration of 20.91s

Notes:
Minibosses will only last 25% of this duration.
Intelligence from *green* int (like mentats) will only count for 33%. So, +60 int from mentats would only be treated as +20 int for the purposes of this duration

**Mind Slay**
Mind Slay has a different effect based on the target:

|Unit|Effect|
|---|----|
|Normal Units| Death - Revive disabled|
|Miniboss Units| -80% current health|
|Fat Boss Units| -50% current health|
|Godzilla| -33% current health|
|Nemesis| -33% current health|
|Commando| Sets health 1 - If killed within 30 seconds, the commando can't revive.|
|Ally Officer| Sets health 1|

Cooldown:
First, the intelligence of the Psychologist is weighted:
```lua
local int = white_int + math.floor(green_int/3) - 100 -- drug int counts for one third

local int_value_decay = 1.2
cd_int_factor = 133.2 - math.min( int, 50 ) * int_value_decay
while int > 50 do
	int = int - 50
	int_value_decay = int_value_decay * 0.500 -- (Down from .594 in AM)
	cd_int_factor = cd_int_factor - math.min(int, 50) * int_value_decay
end
```

Then, this is multiplied against a value based on how much damage dealt and to what type of target, plus a flat amount based on the target type.
```lua
cd_int_factor*cd_hp_factor+cd_constant
```

|Unit|HP Factor|Constant|
|---|----|----|
|Normal Units| ```math.min(math.max(0.75*hp/800.0+0.25*math.max(hp-800, 0)/1200.0, 0.1), 1.0)``` | 3 |
|Miniboss Units| ```math.min(math.max(0.75*hp/800.0+0.25*math.max(hp-800, 0)/1200.0, 0.1), 0.45+1.2*(1 if NM, 2 if Ext))``` | ```12 + (hp - 12000)/1500 + .25 * (playerCount - 1)``` |
|Fat Boss Units| ```math.min( math.max((.75 * reducedHp / 800) + (.25 * math.max(reducedHp-800, 0) / 1200), 1), 3.0)``` | ```reducedHp / 500```

Finally, this is multiplied against a distance multiplier (more duration if target is far away) and ally multiplier (less duration for each *alive* player)
```lua
local ally_mult = 1.09838 * math.pow(0.94, 2.3 * math.sqrt(playersAlive))

local dist_mult = 0
if distance < 1200 then
	dist_mult = 0.9
elseif distance > 4200 then
	dist_mult = 1.5
else
	dist_mult = (distance + 3300)*0.0002
end
```

## Pyrotechnician

**Epic Bonus**
Flamethrower projectile will bounce to one extra enemy per level. (At level one, it can hit up to 9 total targets)

## Sniper

**Epic Bonus**
Fade delay before stealth is reduced and move speed is increased
```
 Hero Level  | 1   | 51   | 52   | 53   | 54   | 55   | 
 Fade Delay  | 5s  | 4.4s | 3.8s | 3.2s | 2.6s | 2.0s |
 Move Speed  | 0   | +15  | +30  | +45  | +60  | +75  |
 ```

## Tactician

**Epic Bonus**
+1 level to Pep Talk per epic level.
```
 Hero Level  | 1   | 10  | 20  | 30  | 40  | 51  | 52  | 53  | 54  | 55  | 
 Duration    | 20  | 20  | 20  | 20  | 20  | 22  | 24  | 26  | 28  | 30  |
 +Damage(%)  | 10  | 15  | 20  | 25  | 30  | 32  | 34  | 36  | 38  | 40  |
 +Armor      |  1  |  2  |  3  |  4  |  5  |  5  |  5  |  5  |  5  |  5  |
 ```

**Aura Prioritization**
When an aura skill is activated, all other auras will have 50% of their level (rounded down) removed. Those removed levels are then added to the prioritized aura.
Ex: Have aura skills at 10, 5, 4 and prioritize the level 10 one. This sets the levels to 14, 3, 2.

**Ion Strike**
Ion strike damage will deal 90% of its damage as normal, but 10% of it will pierce nanites.
If Ion kills a normal enemy, it will not be revivable.
If Ion kills a commando, it can be revived, but it will revive with 0 mana.
A radiation fragment that is ioned by players will temporarily incur a penalty:
+ Radiation fragments can spawn now even if in the safe limit
+ Radiation fragments will spawn slightly faster
+ The number of fragments spawned is slightly increased (similar to fallout)
+ All radlets spawned will last slightly longer. Radlets spawned from the fragment killed by ion strike will last additionally 30-90 seconds longer.
This penalty stacks exponentially in the form: ```newPenalty = oldPenalty + 1 + floor(oldPenalty/3)```

## Watchman

**Epic Bonus**
Custom Loadout skill is given an additional skill point to spend.

# Customizations
## Weapons
## Armor
## Traits
## Specializations
## Talents

# Items

**Stims**
+ Units with Resurrection Sickness can not be affected by stims (except the Psycho)

**Drugs**
+ Effects of each drug are reduced when that specific drug has more than 4 stacks.

|Count|Buffout|Speed|Mentat|Penalty|
|-------|--------|-------|--------|---|
|1|200|30|20|
|2|400|60|40|
|3|600|90|60|
|4|800|120|80|
|5|920|140|96|-40%
|6|1000|156|104|-60%
|7|1040|164|108|-80%
|8|1060|168|110|-90%

Note Traits:
Flower Child will increase these numbers: +200%
Chemical Reliance will reduce these numbers: -50%. 
Flower Child + Chemical Reliance (mutation on Maverick) will increase: +50%

+ Experience Rate is reduced based on the *total* number of drugs currently active. This effect is affected by the Chemical Reliance Trait (CR) and the Chemistry Specialization (C)

|Count|XP|CR|C|CR + C|
|-------|--------|-------|--------|---|
|1|-|-|-|-|
|2|-|-|-|-|
|3|-|-|-|-|
|4|-|-|-|-|
|5|-10%|-|-5%|-|
|6|-50%|-|-25%|-|
|7|-90%|-10%|-75%|-5%|
|8|-99%|-50%|-90%|-25%|



# Map / Objectives

## General
## Restore Power

### Explosion Chance

Reactors check for explosion at the *start* of every beam, so it is safe to let a beam fully drain.
The chance for explosion is based on the player count, the game difficulty, previous explosions, and the number of beams the current *unit* has contributed. The unit's first beam can *never* cause an explosion. All previous explosions will decrement the beam count of a unit by 1, so after 1 explosion, a unit can contribute two beams with a 0% chance of explosion, and the third beam has the same chance of exploding as the second beam does on a fresh reactor. All beam counts and explosion counts are reset if the tor falls back to 0 energy.

## Rescue Civilians
## Radiation

# Enemies

## Units

### Mutants

**Block**
Mutants reduce all incoming damage by 30. This can not reduce the damage to less than 4.

## Bosses

### All Bosses

**True Sight**
All bosses have true sight of 1500 around them

### Common "Fat" Bosses
All "Fat" bosses (Abomination, Horror, Super Mutant, Godzilla) share some characteristics

**Heavy Hit**
All basic attacks from the boss still deal 50% damage to their target if the attack would be evaded. This can cause injuries like normal.

**Hardiness**
All fat bosses reduce all incoming damage by 2. This could reduce damage to 0.

**Vibrations**
All nearby vehicles and contraptions (within 320 radius) take 5% total health + 50 flat damage *per second*

