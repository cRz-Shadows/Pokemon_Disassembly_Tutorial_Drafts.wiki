This tutorial is based on the dynamic level scaling gym leaders from the romhack Crystal Legacy. Implementing dynamic level scaling for only a few select teams is relatively straightforward.

If you want a trainer to have variable teams for all 16 badges rather than just a few select ones, it will be more efficient to implement the tutorial for [allowing more trainer parties, with individual DVs, stat experience, nicknames, variable teams, etc](../wiki/Allow-more-trainer-parties,-with-individual-DVs,-stat-experience,-nicknames,-variable-teams,-etc) and use its [trainer type flag for variable parties](../wiki/Allow-more-trainer-parties,-with-individual-DVs,-stat-experience,-nicknames,-variable-teams,-etc#6-add-a-trainer-type-flag-for-variable-parties) instead.

We will first give an example using Chuck. If you want level scaling on a different trainer, the process is the same, just replace mentions of Chuck with whatever trainer you wish to add level scaling to.

## 1: First you should define rematch teams
In [data/trainers/parties.asm](../blob/master/data/trainers/parties.asm), define your teams for Chuck, for example:

``` diff
    ...
    db -1 ; end

ChuckGroup:
-	; CHUCK (1)
+	; CHUCK (1): If you battle Chuck first
	db "CHUCK@", TRAINERTYPE_MOVES
	db 27, PRIMEAPE,   LEER, RAGE, KARATE_CHOP, FURY_SWIPES
	db 30, POLIWRATH,  HYPNOSIS, MIND_READER, SURF, DYNAMICPUNCH
	db -1 ; end
+
+	; CHUCK (2): If you battle Chuck second
+	db "CHUCK@", TRAINERTYPE_ITEM_MOVES
+	db 35, HITMONTOP, NO_ITEM,      TRIPLE_KICK, ROLLING_KICK, DIG, PURSUIT
+	db 35, SUDOWOODO, NO_ITEM,      ROCK_SLIDE, THUNDERPUNCH, LOW_KICK, FAINT_ATTACK
+	db 34, PRIMEAPE,  NO_ITEM,      LOW_KICK, KARATE_CHOP, ICE_PUNCH, RAGE
+	db 35, PINSIR,    NO_ITEM,      ROCK_SMASH, TWINEEDLE, VICEGRIP, HARDEN
+	db 36, POLIWRATH, BLACKBELT_I,  HYPNOSIS, MIND_READER, SURF, DYNAMICPUNCH
+	db -1 ; end
+
+	; CHUCK (3): If you battle Chuck third
+	db "CHUCK@", TRAINERTYPE_ITEM_MOVES
+	db 37, HITMONTOP,  NO_ITEM,       TRIPLE_KICK, ROLLING_KICK, DIG, PURSUIT
+	db 37, SUDOWOODO,  NO_ITEM,       ROCK_SLIDE, THUNDERPUNCH, LOW_KICK, FAINT_ATTACK
+	db 37, PRIMEAPE,   NO_ITEM,       DYNAMICPUNCH, KARATE_CHOP, ROCK_SLIDE, RAGE
+	db 37, PINSIR,     NO_ITEM,       SUBMISSION, TWINEEDLE, STRENGTH, SWORDS_DANCE
+	db 38, POLIWRATH,  BLACKBELT_I,   ICE_PUNCH, MIND_READER, SURF, DYNAMICPUNCH
+	db -1 ; end

ClairGroup:
...
```

If you want more than three teams, then you can keep defining more in exactly the same way after the third team. Keep in mind `TRAINERTYPE_ITEM_MOVES` in this case means you can define items, however you can use other trainer types. Look through the file for examples if you want them.

## 2: Define trainer_constants for each new team
In [constants/trainer_constants.asm](../blob/master/constants/trainer_constants.asm), add constants for your newly defined teams:

``` diff
const JASMINE1

	trainerclass CHUCK ; 7
	const CHUCK1
+   const CHUCK2
+   const CHUCK3

	trainerclass CLAIR ; 8
```

Remember if you have more than three teams to add constants for them here too.

## 3: Write the scaling script
In [maps/CianwoodGym.asm](../blob/master/maps/CianwoodGym.asm), edit:
``` diff
    ...
    closetext
	winlosstext ChuckLossText, 0
+    ;  Level scaling if statments
+	readvar VAR_BADGES
+	ifequal 6, .SeventhBadge
+	ifequal 5, .SixthBadge
+	ifequal 4, .FifthBadge
+.FifthBadge:
	loadtrainer CHUCK, CHUCK1
+	sjump .CianwoodGymChuckScriptEnd
+.SixthBadge:
+	loadtrainer CHUCK, CHUCK2
+	sjump .CianwoodGymChuckScriptEnd
+.SeventhBadge:
+	loadtrainer CHUCK, CHUCK3
+	sjump .CianwoodGymChuckScriptEnd
+.CianwoodGymChuckScriptEnd:
	startbattle
	reloadmapafterbattle
	setevent EVENT_BEAT_CHUCK
    ...
```

Now Chuck should level scale. 

## 3.1: Optional
Since you can't possibly fight Chuck in base Crystal with less than 4 or greater than 6 badges prior, this works here. If your hack allows this to happen, you should either define more teams for other badges like shown in section 5, or change the lowest badge to a less than and the highest badge to greater than like so:

```diff
-   ifequal 6, .SeventhBadge
+   ifgreater 5, .SeventhBadge
	ifequal 5, .SixthBadge
-	ifequal 4, .FifthBadge
+   ifless 5, .FifthBadge
```

## 4: Other Gym Leaders

The process is almost exactly the same for other gym leaders. We will quickly go over Jasmine and Pryce here since badges 5, 6 and 7 are able to be played in any order in base Crystal.

In [data/trainers/parties.asm](../blob/master/data/trainers/parties.asm), define your teams for Jasmine and Pryce, for example:

``` diff
    ...
    db -1 ; end
    
PryceGroup:
-	; PRYCE (1)
+   ; PRYCE (1): If you battle Pryce first
	db "PRYCE@", TRAINERTYPE_MOVES
	db 27, SEEL,       HEADBUTT, ICY_WIND, AURORA_BEAM, REST
	db 29, DEWGONG,    HEADBUTT, ICY_WIND, AURORA_BEAM, REST
	db 31, PILOSWINE,  ICY_WIND, FURY_ATTACK, MIST, BLIZZARD
	db -1 ; end
+
+   ; PRYCE (2): If you battle Pryce second
+	db "PRYCE@", TRAINERTYPE_ITEM_MOVES
+	db 33, CLOYSTER,  NO_ITEM,      SURF, SPIKES, AURORA_BEAM, RAIN_DANCE
+	db 34, SNEASEL,   NO_ITEM,      FAINT_ATTACK, METAL_CLAW, REFLECT, ICE_PUNCH
+	db 33, JYNX,      NO_ITEM,      ICE_PUNCH, PSYCHIC_M, RAIN_DANCE, LOVELY_KISS
+	db 34, DEWGONG,   NO_ITEM,      SURF, AURORA_BEAM, SNORE, REST
+	db 35, PILOSWINE, GOLD_BERRY,   HEADBUTT, EARTHQUAKE, ROCK_SMASH, BLIZZARD
+	db -1 ; end
+
+	; PRYCE (3): If you battle Pryce third
+	db "PRYCE@", TRAINERTYPE_ITEM_MOVES
+	db 37, CLOYSTER,    NO_ITEM,     SURF, SPIKES, AURORA_BEAM, RAIN_DANCE
+   db 37, SNEASEL,     NO_ITEM,     FAINT_ATTACK, METAL_CLAW, REFLECT, BLIZZARD	
+   db 37, JYNX,        NO_ITEM,     ICE_PUNCH, PSYCHIC_M, SHADOW_BALL, LOVELY_KISS
+	db 37, DEWGONG,     NO_ITEM,     SURF, AURORA_BEAM, SNORE, REST
+	db 38, PILOSWINE,   GOLD_BERRY,  HEADBUTT, EARTHQUAKE, ROCK_SMASH, BLIZZARD
+	db -1 ; end

JasmineGroup:
-	; JASMINE (1)
+   ; JASMINE (1): If you battle Jasmine first
	db "JASMINE@", TRAINERTYPE_MOVES
	db 30, MAGNEMITE,  THUNDERBOLT, SUPERSONIC, SONICBOOM, THUNDER_WAVE
	db 30, MAGNEMITE,  THUNDERBOLT, SUPERSONIC, SONICBOOM, THUNDER_WAVE
	db 35, STEELIX,    SCREECH, SUNNY_DAY, ROCK_THROW, IRON_TAIL
	db -1 ; end
+
+   ; JASMINE (2): If you battle Jasmine second
+	db "JASMINE@", TRAINERTYPE_ITEM_MOVES
+	db 35, SKARMORY, NO_ITEM,     SPIKES, DRILL_PECK, SWAGGER, STEEL_WING
+	db 35, CORSOLA,  NO_ITEM,     RAIN_DANCE, SURF, RECOVER, ANCIENTPOWER
+	db 35, MAGNETON, NO_ITEM,     THUNDERBOLT, TRI_ATTACK, RAIN_DANCE, THUNDER
+	db 36, SCIZOR,   FOCUS_BAND,  TWINEEDLE, METAL_CLAW, AGILITY, SWORDS_DANCE
+	db 36, STEELIX,  QUICK_CLAW,  CRUNCH, EARTHQUAKE, ROCK_SLIDE, IRON_TAIL
+	db -1 ; end
+
+	; JASMINE (3): If you battle Jasmine third
+	db "JASMINE@", TRAINERTYPE_ITEM_MOVES
+	db 37, SKARMORY, NO_ITEM,     SPIKES, DRILL_PECK, SWAGGER, STEEL_WING
+	db 37, CORSOLA,  NO_ITEM,     RAIN_DANCE, SURF, RECOVER, ANCIENTPOWER
+	db 37, MAGNETON, NO_ITEM,     THUNDERBOLT, TRI_ATTACK, RAIN_DANCE, THUNDER
+	db 38, SCIZOR,   FOCUS_BAND,  TWINEEDLE, METAL_CLAW, AGILITY, SWORDS_DANCE
+	db 38, STEELIX,  QUICK_CLAW,  CRUNCH, EARTHQUAKE, ROCK_SLIDE, IRON_TAIL
+	db -1 ; end

ChuckGroup:
...

```

Then in [constants/trainer_constants.asm](../blob/master/constants/trainer_constants.asm), edit:
``` diff
    ...
	trainerclass PRYCE ; 5
	const PRYCE1
+   const PRYCE2
+   const PRYCE3

	trainerclass JASMINE ; 6
	const JASMINE1
+   const JASMINE2
+   const JASMINE3

	trainerclass CHUCK ; 7
    ...
```

Then in [maps/OlivineGym.asm](../blob/master/maps/OlivineGym.asm), edit:
``` diff
    ...
    winlosstext Jasmine_BetterTrainer, 0
+	;  Level scaling if statments
+	readvar VAR_BADGES
+	ifequal 6, .SevenBadges
+	ifequal 5, .SixBadges
+	ifequal 4, .FiveBadges
+.FiveBadges:
	loadtrainer JASMINE, JASMINE1
+	sjump .OlivineGymJasmineScriptEnd
+.SixBadges:
+	loadtrainer JASMINE, JASMINE2
+	sjump .OlivineGymJasmineScriptEnd
+.SevenBadges:
+	loadtrainer JASMINE, JASMINE3
+	sjump .OlivineGymJasmineScriptEnd
+.OlivineGymJasmineScriptEnd
    startbattle
    ...
```

And finally in [maps/MahoganyGym.asm](../blob/master/maps/MahoganyGym.asm), edit:
``` diff
    ...
    winlosstext PryceText_Impressed, 0
+	;  Level scaling if statments
+	readvar VAR_BADGES
+	ifequal 6, .SevenBadges
+	ifequal 5, .SixBadges
+	ifequal 4, .FiveBadges
+.FiveBadges:
	loadtrainer PRYCE, PRYCE1
+	sjump .MahoganyGymPryceScriptEnd
+.SixBadges:
+	loadtrainer PRYCE, PRYCE2
+	sjump .MahoganyGymPryceScriptEnd
+.SevenBadges:
+	loadtrainer PRYCE, PRYCE3
+	sjump .MahoganyGymPryceScriptEnd
+.MahoganyGymPryceScriptEnd:
    startbattle
    ...
```

Now Chuck, Jasmine and Pryce should level scale to your number of badges.


## 5: Modifying the script to your liking

Notice we have only covered badges 5, 6 and 7. If you want to make teams variable for different badge numbers, change the numbers on these lines like so:

``` diff
    ...
-    ifequal 6, .SeventhBadge
+    ifequal 2, .ThirdBadge
-	 ifequal 5, .SixthBadge
+    ifequal 1, .SecondBadge
-	 ifequal 4, .FifthBadge
+    ifequal 0, .FirstBadge
-.FifthBadge:
+.FirstBadge:
	loadtrainer CHUCK, CHUCK1
	sjump .CianwoodGymChuckScriptEnd
-.SixthBadge:
+.SecondBadge:
	loadtrainer CHUCK, CHUCK2
	sjump .CianwoodGymChuckScriptEnd
-.SeventhBadge:
+.ThirdBadge:
	loadtrainer CHUCK, CHUCK3
	sjump .CianwoodGymChuckScriptEnd
.CianwoodGymChuckScriptEnd:
...
```

If you want more than three variable teams, make sure you have defined more than three teams/constants in steps 1 and 2, then you can add more like so:

``` diff
+	readvar VAR_BADGES
+   ifequal 7, .EighthBadge
	ifequal 6, .SeventhBadge
	ifequal 5, .SixthBadge
	ifequal 4, .FifthBadge
.FifthBadge:
	loadtrainer CHUCK, CHUCK1
	sjump .CianwoodGymChuckScriptEnd
.SixthBadge:
	loadtrainer CHUCK, CHUCK2
	sjump .CianwoodGymChuckScriptEnd
.SeventhBadge:
	loadtrainer CHUCK, CHUCK3
	sjump .CianwoodGymChuckScriptEnd
+.EighthBadge:
+	loadtrainer CHUCK, CHUCK3
+	sjump .CianwoodGymChuckScriptEnd
.CianwoodGymChuckScriptEnd:
```
