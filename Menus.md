The text/menus folder contains data related to menu text. It follows the typical format for text strings, with the index of the string on the left and the text data with that index on the right, seperated by an equals sign. Two of the files have only one entry.

Example:

00=STR:[S]

01=SKL:[S]

02=WLV:[S]

03=SPD:[S]

...

## Files in text/menus

### _btl_cmds.txt_

The list of commands the player can select from when they press A over a non-tile unit. Contains one entry, with [#] acting as a linebreak.

**Values**: 0x00

**Max Length**: 9 per line (based on textbox length).



### _combat.txt_

The lines that display during battle animations. The names of characters and items that display as part of these lines are handled elsewhere by the code.
 
Note that the line for a critical hit (0x04) is hard-coded at another spot in the ROM as it behaves oddly, so the value you put in this file for it will most likely be ignored. Contact Polinym if you need to change this.

**Values**: 0x00

**Max Length**: 26 including control codes.



### _menus.txt_

This contains a bunch of miscellaneous strength used by various menus in the game. In the ROM, these lines are terminated by two different control codes in a seemingly random pattern. These control codes are included in this file as [S] and [#] to indicate the end of the string. Do not remove these from their respective lines or the text may not be handled properly by the game.

Since there's no discernable order to the organization of these lines, you'll have to use your own knowledge of the game or trial-end-error to figure out what text goes where.

**Values**: 0x00-0x47

**Max Length**: Depends on menu size


### _preparations.txt_

This is the text for the menu appears right before the preparations screen is opened. It uses [#] as a linebreak.

**Values**: 0x00

**Max Length**: Length of the menu box

