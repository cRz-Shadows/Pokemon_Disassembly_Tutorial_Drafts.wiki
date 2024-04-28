The process of expanding the bag is short and simple. `THIS WILL BREAK PREVIOUS SAVE COMPATABILITY` as entering the bag will cause the game to freeze and stop accepting inputs. Newly created saves should work fine.

## 1. Move around wram

If we want to expand the bag, we need space to expand them in [ram/wram.asm](../blob/master/ram/wram.asm). 

 Due to cleanup routines, the four bag space declarations must stay in the same order, however they do not have to stay directly next to each other. Luckily this section has some free space not far below the original declaration, so we can move the declarations for the balls and PC item bags:

```diff
wNumItems:: db
wItems:: ds MAX_ITEMS * 2 + 1

wNumKeyItems:: db
wKeyItems:: ds MAX_KEY_ITEMS + 1

- wNumBalls:: db
- wBalls:: ds MAX_BALLS * 2 + 1

- wNumPCItems:: db
- wPCItems:: ds MAX_PC_ITEMS * 2 + 1

+ ; wNumBalls:: db
+ ; wBalls:: ds MAX_BALLS * 2 + 1

+ ; wNumPCItems:: db
+ ; wPCItems:: ds MAX_PC_ITEMS * 2 + 1

...

wMobileBattleRoomSceneID::                        db

+ wNumBalls:: db
+ wBalls:: ds MAX_BALLS * 2 + 1
+	ds 23
-	ds 49

; fight counts

...

wErinFightCount::    db

+ wNumPCItems:: db
+ wPCItems:: ds MAX_PC_ITEMS * 2 + 1
-	ds 100

wEventFlags:: flag_array NUM_EVENTS
...
```


## 2. Increase bag size

Inside of [constants/item_data_constants.asm](../blob/master/constants/item_data_constants.asm), all we need to do is increase the item bag size now. By moving the ball and PC item bag storage elsewhere, we have cleared `(12 * 2 + 1) + (50 * 2 + 1) = 126` bytes of storage for our item bag. Since each item takes up two bytes, this gives us an extra 64 items we can store. Note that we have to decrease the PC item storage by one, since the whole 50 items would not quite fit in 100 bytes:

``` diff

- DEF MAX_ITEMS     EQU 20
+ DEF MAX_ITEMS     EQU 84
DEF MAX_BALLS     EQU 12
DEF MAX_KEY_ITEMS EQU 25
- DEF MAX_PC_ITEMS  EQU 50
+ DEF MAX_PC_ITEMS EQU 49
```

Now your bag should be able to store 84 items. Again, this will break previous saves if the bag is entered, so remember to create a new save game after implementing this.
