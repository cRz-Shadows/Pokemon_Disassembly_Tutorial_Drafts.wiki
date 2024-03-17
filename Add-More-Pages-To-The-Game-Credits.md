Adding the hack creators, sprite artists, and authors of tutorials you followed to the game credits is nice to do. We will add three example pages: one with a single name, one with four names, and another which thanks the Pret team.

## 1: Add text for the new credits pages
There is a limit of 19 characters maximum for each line. Note that we need to add whitespace at the start of the line to center the text. The number of spaces depends on the length of the text. In general if you want the same formatting as the base game credits, you can work out the number of spaces using the formula `ceil((19 - NUM_CHARACTERS) / 2)`:

In [data/credits_strings.asm](../blob/master/data/credits_strings.asm), add the names you want to add to the credits as well as any page titles, for example:
``` diff
.TextTranslation:     db "  TEXT TRANSLATION@"
.PaadTesting:         db "    PAAD TESTING@"
+.CreatedBy:		  db "     CREATED BY@"
+.Creator: 		      db "    CRZ SHADOWS@"
+.Devs:				  db "     DEVELOPERS@"
+.Dev1: 		      db "     DEVELOPER1@"
+.Dev2: 		      db "     DEVELOPER2@"
+.Dev3: 		      db "     DEVELOPER3@"
+.Dev4: 		      db "     DEVELOPER4@"
+.Pret:               db "  THANK YOU TO THE"
+					next " PRET TEAM FOR THE"
+					next "    POKECRYSTAL"
+					next "    DISASSEMBLY@"

.Copyright:
```

Then above this in the same file, add entries for each new string you defined:
``` diff
    dw .TextTranslation
    dw .PaadTesting
+   dw .CreatedBy
+   dw .Creator
+   dw .Devs
+   dw .Dev1
+   dw .Dev2
+   dw .Dev3
+   dw .Dev4
+   dw .Pret
    assert_table_length NUM_CREDITS_STRINGS
```

## 2: Define constants
In [constants/credits_constants.asm](../blob/master/constants/credits_constants.asm), define constants for each string and entry combo you defined in part 1:

``` diff
    const TEXT_TRANSLATION
    const PAAD_TESTING
+   const CREATEDBY
+   const CREATOR
+   const DEVS
+   const DEV1
+   const DEV2
+   const DEV3
+   const DEV4
+   const PRET
DEF NUM_CREDITS_STRINGS EQU const_value
```

## 3: Display the new credits screens
In [data/credits_script.asm](../blob/master/data/credits_script.asm), we need to define how we want the credits to display. I have chosen to have our new credits display before the existing ones, however you can also display them after or replacing existing entries if you wish.

The important parts to understand here are:

- The numbers in the code which places text on the page refer to the line it will be placed on. There are 6 lines (0 to 5) which can be used per page, assuming you stick with the original formatting. The top line is usually used for a page title.
    ```
	    db             MODERATORS, 0
        db       MOD1, 1
        db       MOD2, 2
        db       MOD3, 3
        db       MOD4, 4
    ```

- When we have only one name on a page, we can use the 1st line instead of the 0th line for the title, to better center the text on the page.
    ```
        db             CREATEDBY, 1
        db       CREATOR, 2
    ```

- This waits for the specified time, in this case 12, then switches to the next page
    ```
        db CREDITS_WAIT, 12
    ```

- This code updates the banner/page style. The number determines the background. You can use 0 for Pichu, 1 for Smoochum, 2 for Ditto, or 3 for Igglybuff. Adding new banner designs is outwith the scope of this tutorial.
    ```
        ; Update the banner.
	    db CREDITS_SCENE, 2 ; Ditto
    ```

- This clears the existing banner, and should be used before updating the banner to something new.
    ```
    ; Clear the banner.
	    db CREDITS_CLEAR

	    db CREDITS_WAIT, 1
    ```

To add our two new pages in using the Ditto scene, edit [data/credits_script.asm](../blob/master/data/credits_script.asm):

``` diff
; Play the credits music.
	db CREDITS_MUSIC

	db CREDITS_WAIT2, 10

	db CREDITS_WAIT, 1

+   ; Update the banner.
+	db CREDITS_SCENE, 2 ; Ditto
+
+	db             CREATEDBY, 1
+	db       CREATOR, 2
+
+	db CREDITS_WAIT, 12
+
+   db             MODERATORS, 0
+	db       MOD1, 1
+	db       MOD2, 2
+	db       MOD3, 3
+	db       MOD4, 4
+
+	db CREDITS_WAIT, 12
+
+; Clear the banner.
+	db CREDITS_CLEAR
+
+	db CREDITS_WAIT, 1
+
+; Update the banner.
+	db CREDITS_SCENE, 3 ; Igglybuff
+
+	db             PRET, 1
+
+   db CREDITS_WAIT, 12
+
+; Clear the banner.
+	db CREDITS_CLEAR
+
; Update the banner.
	db CREDITS_SCENE, 0 ; Pichu
```

Now the new pages should display before the existing credits.