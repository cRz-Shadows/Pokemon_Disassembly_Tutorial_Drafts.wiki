Healing at the Pokemon Center is tedious and slow. Is there really a need to prompt the player with a yes/no box for healing? We will go over two methods of speeding this up:

## 1. Fast heal with zero text

This method involves removing all text so you just give the  nurse the pokemon, and they immediately get healed and given back to you.

In [engine/events/std_scripts.asm](../blob/master/engine/events/std_scripts.asm), remove all of the useless text in PokecenterNurseScript. We'll also make the player face down so players on high speeds don't accidently spam A too much and restart:

```diff
PokecenterNurseScript:
; EVENT_WELCOMED_TO_POKECOM_CENTER is never set

-	opentext
-	checktime MORN
-	iftrue .morn
-	checktime DAY
-	iftrue .day
-	checktime NITE
-	iftrue .nite
-	sjump .ok
-
-.morn
-	checkevent EVENT_WELCOMED_TO_POKECOM_CENTER
-	iftrue .morn_comcenter
-	farwritetext NurseMornText
-	promptbutton
-	sjump .ok
-.morn_comcenter
-	farwritetext PokeComNurseMornText
-	promptbutton
-	sjump .ok
-
-.day
-	checkevent EVENT_WELCOMED_TO_POKECOM_CENTER
-	iftrue .day_comcenter
-	farwritetext NurseDayText
-	promptbutton
-	sjump .ok
-.day_comcenter
-	farwritetext PokeComNurseDayText
-	promptbutton
-	sjump .ok
-
-.nite
-	checkevent EVENT_WELCOMED_TO_POKECOM_CENTER
-	iftrue .nite_comcenter
-	farwritetext NurseNiteText
-	promptbutton
-	sjump .ok
-.nite_comcenter
-	farwritetext PokeComNurseNiteText
-	promptbutton
-	sjump .ok
-
-.ok
-	; only do this once
-	clearevent EVENT_WELCOMED_TO_POKECOM_CENTER
-
-	farwritetext NurseAskHealText
-	yesorno
-	iffalse .done
-
-	farwritetext NurseTakePokemonText
-	pause 20
	special StubbedTrainerRankings_Healings
	turnobject LAST_TALKED, LEFT
	pause 10
	special HealParty
	playmusic MUSIC_NONE
	setval HEALMACHINE_POKECENTER
	special HealMachineAnim
	pause 30
	special RestartMapMusic
	turnobject LAST_TALKED, DOWN
	pause 10

	checkphonecall ; elm already called about pokerus
	iftrue .no
	checkflag ENGINE_CAUGHT_POKERUS
	iftrue .no
	special CheckPokerus
	iftrue .pokerus
.no
-
-	farwritetext NurseReturnPokemonText
	pause 20

.done
-	farwritetext NurseGoodbyeText
-
	turnobject LAST_TALKED, UP
	pause 10
	turnobject LAST_TALKED, DOWN
	pause 10
+   turnobject PLAYER, DOWN
-
-	waitbutton
-	closetext
	end

.pokerus
+   opentext
	; already cleared earlier in the script
	checkevent EVENT_WELCOMED_TO_POKECOM_CENTER
	iftrue .pokerus_comcenter
	farwritetext NursePokerusText
	waitbutton
	closetext
	sjump .pokerus_done

.pokerus_comcenter
	farwritetext PokeComNursePokerusText
	waitbutton
	closetext

.pokerus_done
	setflag ENGINE_CAUGHT_POKERUS
	specialphonecall SPECIALCALL_POKERUS
	end
```

Now you can heal quickly with no text or prompt!

You can optionally remove the pokerus text too:

``` diff
.pokerus
-   opentext
-	; already cleared earlier in the script
-	checkevent EVENT_WELCOMED_TO_POKECOM_CENTER
-	iftrue .pokerus_comcenter
-	farwritetext NursePokerusText
-	waitbutton
-	closetext
-	sjump .pokerus_done
-
-.pokerus_comcenter
-	farwritetext PokeComNursePokerusText
-	waitbutton
-	closetext
-
-.pokerus_done
	setflag ENGINE_CAUGHT_POKERUS
	specialphonecall SPECIALCALL_POKERUS
	end
```


## 2. First time use of the pokecenter gives full text as a tutorial than shortened text any time after

This is what is used in the romhack Crystal Legacy. The first time the pokecenter heal is used, the player is given the complete healing text. This is useful for players who may be new to pokemon. After you have healed once, you are shown a shortened version of this text which scrolls automatically. This means it is only one button press for subsequent heals.

In [engine/events/std_scripts.asm](../blob/master/engine/events/std_scripts.asm), edit PokecenterNurseScript like so:

``` diff
PokecenterNurseScript:
-; EVENT_WELCOMED_TO_POKECOM_CENTER is never set
-
-	opentext
	checktime MORN
	iftrue .morn
	checktime DAY
	iftrue .day
	checktime NITE
	iftrue .nite
    sjump .ok

.morn
	checkevent EVENT_WELCOMED_TO_POKECOM_CENTER
+   iffalse .morn_comcenter
-	iftrue .morn_comcenter
-	farwritetext NurseMornText
-	promptbutton
-	sjump .ok
+   sjump .end_comcenter
.morn_comcenter
-	farwritetext PokeComNurseMornText
+   opentext
+   farwritetext NurseMornText
	promptbutton
-	sjump .ok
+   sjump .ok_first_time

.day
	checkevent EVENT_WELCOMED_TO_POKECOM_CENTER
+   iffalse .day_comcenter
-	iftrue .day_comcenter
-	farwritetext NurseDayText
-	promptbutton
-	sjump .ok
+   sjump .end_comcenter
.day_comcenter
-	farwritetext PokeComNurseDayText
+   opentext
+   farwritetext NurseDayText
	promptbutton
-	sjump .ok
+   sjump .ok_first_time

.nite
	checkevent EVENT_WELCOMED_TO_POKECOM_CENTER
+   iffalse .nite_comcenter
-	iftrue .nite_comcenter
-	farwritetext NurseNiteText
-	promptbutton
-	sjump .ok
+   sjump .end_comcenter
.nite_comcenter
-	farwritetext PokeComNurseNiteText
+   opentext
+   farwritetext NurseNiteText
	promptbutton
-	sjump .ok
+   sjump .ok_first_time

+.ok_first_time
+   farwritetext NurseAskHealText
+	yesorno
+	iffalse .no_heal
+	farwritetext NurseTakePokemonText
+	waitbutton
+	closetext
+	sjump .ok
+.no_heal
+	closetext
+	sjump .done
+
+.end_comcenter
+   opentext
+	farwritetext NurseTakePokemonText
+	pause 40
+	closetext
+	sjump .ok

.ok
-	; only do this once
-	clearevent EVENT_WELCOMED_TO_POKECOM_CENTER
-
-	farwritetext NurseAskHealText
-	yesorno
-	iffalse .done
-
-	farwritetext NurseTakePokemonText
	pause 20
	special StubbedTrainerRankings_Healings
	turnobject LAST_TALKED, LEFT
	pause 10
	special HealParty
	playmusic MUSIC_NONE
	setval HEALMACHINE_POKECENTER
	special HealMachineAnim
	pause 30
	special RestartMapMusic
	turnobject LAST_TALKED, DOWN
	pause 10

	checkphonecall ; elm already called about pokerus
	iftrue .no
	checkflag ENGINE_CAUGHT_POKERUS
	iftrue .no
	special CheckPokerus
	iftrue .pokerus
.no
-
-	farwritetext NurseReturnPokemonText
+   checkevent EVENT_WELCOMED_TO_POKECOM_CENTER
+	iffalse .NurseReturnPokemonText
	pause 20
+.donetext
+	opentext
+	farwritetext NurseReturnPokemonShortText
+	pause 40
+	farwritetext NurseGoodbyeText
+	pause 40
+	closetext
.done
-	farwritetext NurseGoodbyeText
-
	turnobject LAST_TALKED, UP
	pause 10
	turnobject LAST_TALKED, DOWN
	pause 10
-
-	waitbutton
-	closetext
+   turnobject PLAYER, DOWN
	end

+.NurseReturnPokemonText
+	opentext
+	farwritetext NurseReturnPokemonText
+	waitbutton
+	pause 20
+	farwritetext NurseGoodbyeText
+	waitbutton
+	closetext
+	setevent EVENT_WELCOMED_TO_POKECOM_CENTER ; only show text once
+	sjump .done

.pokerus
+   setevent EVENT_WELCOMED_TO_POKECOM_CENTER
+	opentext
	; already cleared earlier in the script
	checkevent EVENT_WELCOMED_TO_POKECOM_CENTER
	iftrue .pokerus_comcenter
	farwritetext NursePokerusText
	waitbutton
	closetext
	sjump .pokerus_done

.pokerus_comcenter
+   opentext
	farwritetext PokeComNursePokerusText
	waitbutton
	closetext

.pokerus_done
	setflag ENGINE_CAUGHT_POKERUS
	specialphonecall SPECIALCALL_POKERUS
	end
```

Then in [data/text/std_text.asm](../blob/master/data/text/std_text.asm), add:

``` diff
	done

+NurseReturnPokemonShortText:
+	text "Your #MON are"
+	line "fully healed."
+	done
+
NurseGoodbyeText:
```

Now the first time the player uses the pokemon center heal, they are given the full text, then any time after are given the shortened text.