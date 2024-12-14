# Names

The text/names directory contains all the text for displaying the names of things in the game. They follow a very simple pattern where each line contains the index number for the given name, an equals sign, and the text data associated with that index. 

Example: The playable unit names look like:

01=Mars

02=Sheeda

03=Jeigan

In this example, the name "Mars" is tied to the index 0x01, "Sheeda" to 0x02, and "Jeigan" to 0x03. Simple, eh?

You can change the text on the right side of the equals sign to be whatever you want, though each different file in names has its own length limit per name. Don't edit the values on the left side, and don't add any new lines either. 

## Files in text/names

### _chapters_

The names that display at the start of every chapter. 

**Values**: 0x00 - 0x18 (1 for each chapter)

**Max Length**: Varies, depends on the size of the window drawn via the control code. (See the guide on scripts when it's written)

### _classes_

The names of the game's unit classes. Note: these are seperate from the class names displayed during the game's opening, which are found in text/intro/intro_names.txt. 

**Values**: 0x01 - 0x18 (1 for each class, plus 2 for Mamkute battle animations)

**Max Length**: 13

### _enemy_

The names of the enemy units in the game. Note that some values are unused, which I'll list later.

**Values**: 0x81 - 0xc5

**Max Length**: 13

### _items_

The names of the items. Some values are unused here as well. 

**Values**: 0x01 - 0x5x

**Max Length**: (to-do)

