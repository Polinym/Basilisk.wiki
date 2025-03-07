This page will cover all you need to know about placing units. Basilisk does not have a language for inserting units, instead units can be inserted into the rom using their raw bytestring. It looks scary, but in truth, the bytestring is just a super condensed way to store all unit info.

## The Unit Bytestring

![image](https://github.com/user-attachments/assets/36575255-bf09-4106-9666-ef90e4f7e44b)
![image](https://github.com/user-attachments/assets/ced8b630-e40a-46ab-b616-61e11aa21521)

*Image ID: The bytestrings of all the players and enemies in chapter 1. Notice how the player unit bytestring is bigger than the enemy bytestrings.*

The bytestring has all the data needed to place a unit. Each 2 letter space on the byte string is 1 byte. You could remember what each byte does and mean, but it's much more easy to use the...

## The Unit Maker

![image](https://github.com/user-attachments/assets/e179a444-1dcc-4604-8783-4953f9965028)

The Unit Maker is a new, experimental feature within Basilisk. It is simply a GUI tool to help you make bytestrings for *player* units.

**[Top Bar]**: The top bar is the input and output for the unit maker. You can paste bytestrings you want to modify here, and the bytestring you make in the unit maker will be here at the end.

**[Load]**: If you place a pre-made bytestring into the top bar, hitting load will fill out all the entries in the unit maker with the data of the bytestring. Be careful not to hit it again when making units!

**[Generate]**: By hitting this when all of the unit maker's entries are filled out will generate a byte string and paste it into the top bar. From here, you can place it into your editor of choice.

When you have generated a bytestring, you can put it in *units.txt* to add them to the player army upon map start! Note that units added to your army this way do not join your party before the chapter starts, they join turn 1.

## _ThingMaker.py_

![image](https://github.com/user-attachments/assets/f9d12936-d9d0-478f-9fa5-541080d9e909)

As of update 1.2 (12/14/24), the unit maker is not made to support making enemy units. To do that, you must use the python script titled ThingMaker.py. I can't exactly break down how to use python from top to bottom, but using this script generally goes like this.

* Make an empty list.
* Add units to that list using define_enemy()
* Run make_chapter() using the list as a parameter.

The console will output all the bytestrings of every enemy unit you gave. From there, you can plug it into an *enemies.txt* file of your given chapter.

## Enemy AI

Enemy AI in fe1 functions as such.

* `AI_GUARD`: Unit will stay on a specific tile. Can be combined with a target destination, in which the unit will travel to and stand at if not already standing on it.
* `AI_THIEF`: Unit will seek out villages and chests and pillage them.
* `AI_APPROACH_ATTACK`: Unit will move towards the closest enemy unit and attack (?).
* `AI_FOLLOW_MARS`: Unit will move towards the nearest lord class character.
* `AI_GUARD_POS`: Unit will stand still until an enemy is within range, then they will attack.
* `AI_CHARGE`: Unit will move towards the closest enemy unit and attack. (I'm not sure what the difference between Charge and Approach Attack is. Just use charge.)
* `AI_HEALER`: Unit will heal other enemies with staves. Only use this on staff wielding classes. 
* `AI_CUDDLE`: Unit will surround themselves around your units, but not attack (not sure entirely what this one does)

## _reinforcements.txt_

Reinforcements.txt works just like enemies.txt does, except with 1 byte changed.

![image](https://github.com/user-attachments/assets/94ff676a-b6f5-4c14-b6e5-1d4c7622c779)

The third byte from the right, A.K.A. the "Unknown Byte" is the turn the reinforcements spawn from.
For example, in the image, the byte is 0x01. This means that this enemy will spawn on the turn 1 enemy phase.
As of update 1.2 (12/14/2024), the "mystery byte" inside thingmaker.py is actually the byte telling you what turn to spawn in on! You can replace thingmaker.py's mystery byte with a turn byte, and the output will still function as intended.

## _spawns.txt_

The spawns.txt file lists off the coordinates that player units spawn in when the chapter starts. Note that this only applies to units recruited in the previous chapter and/or units selected for the map. Units that become recruited upon map start are not counted.