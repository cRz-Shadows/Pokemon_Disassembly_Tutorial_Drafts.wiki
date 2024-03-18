The process of expanding the phone contacts is short and simple. `THIS WILL BREAK PREVIOUS SAVE COMPATABILITY!` Newly created saves should work fine.

## 1. Move around wram

If we want to expand the phone contacts list, we need space to expand them in [ram/wram.asm](../blob/master/ram/wram.asm). Luckily there is space directly below wPhoneList to do this:

```diff
...
wStepCount:: db
wPoisonStepCount:: db
-	ds 2
wHappinessStepCount:: db
-	ds 1

wParkBallsRemaining::
wSafariBallsRemaining:: db
wSafariTimeRemaining:: dw

wPhoneList:: ds CONTACT_LIST_SIZE + 1
-
-	ds 22

wLuckyNumberShowFlag:: db
...
```

Which will give us an extra 20 slots for our contacts list, since each contact takes up one byte. Note that we cleared 5 extra bytes, so that we do not overflow WRAMX 1.

## 2. Increase contacts list size

Now inside of [constants/phone_constants.asm](../blob/master/constants/phone_constants.asm), all we need to do is increase the contacts list size. 

``` diff
; maximum number of pokegear contacts
- DEF CONTACT_LIST_SIZE EQU 10
+ DEF CONTACT_LIST_SIZE EQU 30
```

There are 29 phone numbers total in base crystal, so this allows for all contacts to be stored at once. Again, this will break previous save compatability, so remember to start a new game after implementing it.