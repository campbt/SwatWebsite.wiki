Welcome to the SwatWebsite wiki!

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
## Demolitions
## Heavy Ordnance
## Maverick
## Medic
## Psychologist
## Pyrotechnician
## Sniper
## Tactician
## Watchman

# Customizations
## Weapons
## Armor
## Traits
## Specializations
## Talents

# Items

**Stims**
+ Units with Resurrection Sickness can not be affected by stims (except the Psycho)

# Map / Objectives

## General
## Restore Power
## Rescue Civilians
## Radiation

# Enemies