## 1: Allow Learned Moves To Overwrite HM Moves

This is a very simple minor quality of life improvement. Note that if a HM move is overwritten is certain areas, then the pokemon that can learn it is released, the player will no longer have the ability to relearn the HM.

The called function `.hmmove checks whether the move is an HM or not. We can simply remove the call to prevent running this check.

```diff
        pop de
	ld a, d
-       jr c, .hmmove
+	; jr c, .hmmove ; prevent removing HM moves
	pop hl
	add hl, bc
```


## 2: Make Non Tossable Items Unable To Be Deposited To The PC
You can skip this step if you have already implemented [Infinitely Reusable TMs](../wiki/Infinitely-reusable-TMs), as this tutorial [makes all TMs or HMs unable to be deposited to the PC](../wiki/Infinitely-reusable-TMs#7-prevent-depositing-tmhms-into-the-pc).

By default, all non tossable items are able to be deposited to the PC. This means the player can deposit key items required for progression and HMs, both of which don't take up regular bag space so the player would almost never have good reason to deposit them. Preventing this is very simple:

### 1: In [engine/events/pokecenter_pc.asm](../blob/master/engine/events/pokecenter_pc.asm), edit:

```diff
...

        ld a, 1
	ld [wItemQuantityChange], a
-       jr .ContinueDeposit
+	jr .TooImportantToDeposit

.AskQuantity:

...

.NoRoomInPC:
	ld hl, .PlayersPCNoRoomDepositText
	call PrintText
	ret

+.TooImportantToDeposit:
+	ld hl, .TooImportantToDepositText
+	call PrintText
+	ret

.DeclinedToDeposit:

...

.PlayersPCNoRoomDepositText:
	text_far _PlayersPCNoRoomDepositText
	text_end

+.TooImportantToDepositText:
+	text_far _TooImportantToDepositText
+	text_end

PlayerMailBoxMenu:
...
```

### #2: Then in [data/text/common_2.asm](../blob/master/data/text/common_2.asm), edit:
```diff
    ...
	prompt

+_TooImportantToDepositText::
+	text "That's too impor-"
+	line "tant to deposit!"
+	prompt

_PokecenterPCTurnOnText::
    ...
```

Now tossable items will not be depositable into the PC.