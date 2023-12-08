So you want to start editing FE1? Good for you!

## Get an Emulator

If you want actually play your ROM, you're going to need an emulator. You probably already have one if you're even reading this.
Nevertheless, for editing FE1, you'll definitely want to have a debugging emulator so that you can edit things that Basilisk can't. For that, I'd highly reccomend that you use FCEUX, which is also the emulator that I use for this stuff, so yeah. It's tricked out with a whole bunch of debugging features that will aid you. You can get FCEUX from its site here: ( https://fceux.com/web/download.html ) or also on ROMHacking.net ( https://www.romhacking.net/utilities/689/ ).

![fceux2](https://github.com/Polinym/Basilisk/assets/87554464/1e29237e-6522-4f30-9833-d5cdb5b0a675)

If you don't like FCEUX for some reason, Mesen will probably also work, which you can get from its site ( https://www.mesen.ca/ ) or RHDN ( https://www.romhacking.net/utilities/1350/ )

## Get Basilisk

First off, you need to download Basilisk, which you get from the main page here: https://github.com/Polinym/Basilisk
There should be a green button in the top-right of Github that say "<> Code V". Click it, then click "Download Zip", and extract the zip file.

## Patching
The next thing is to patch your Fire Emblem: Ankoku Ryu to Hikari no Tsurugi ROM (the unmodified Japanese one) with the "Modded Patch" .IPS file included in the Basilisk zip folder. 

I unfortunately can't add a download for the ROM without getting yelled at, so just search "fire emblem ankoku ryu rom" in DuckDuckGo or whatever search engine and find a trustworthy download site. <sub>Archive.org doesn't "officially" host copyrighted material, but...</sub>

Once you got your Japanese ROM, use the patching software of your choice to applied the "Modded Patch" .IPS file to a copy of your JPN ROM. For patching, I perfer to use Windhex ( https://www.romhacking.net/utilities/291/ ), but use what you like. ROMHacking.net has an online one here: https://www.romhacking.net/patch/.

This patched ROM will be the base ROM for all of your Basilisk projects. The reason you must use this ROM over anything else is because of all the modifications I've added to FE1 to make your life easier.

With it created, you're ready to start up the application, which is "Basilisk.exe" (the file with the tiny dragon sprite as icon). Once it's started, you'll be greeted with the Basilisk compiler window.

![basalisk](https://github.com/Polinym/Basilisk/assets/87554464/8e01b2b8-b4a3-4e5d-98c7-031aef0aa83c)

## Initial Set-up

Your first task is to tell Basilisk where your base ROM is and where you want to store your projects. For that, use the following settings:

**[Load Base ROM]**: Click this, and use your system's File Explorer to find your modified ROM, the new one you patched earlier. The directory you chose will appear next to this button.

**[Set Project Directory]**: Click this and pick the folder where you want to hold all of your individual Project folders. I'd reccomend naming it "projects" or something.

Below those buttons, you'll see the label "Project Name" with an empty box on the right side. That box is where you input the name of the Project you want to work on. The name here determines where Basilisk will look for data when it comes to opening things like the UnitMaker. So, be sure to put in the name you want your new project to be called here.

**[Generate Project from Template]**: If you haven't created a Project folder, make sure you have a Project Name inputted and then click this. It'll create a new Project inside your overarching projects folder for you to work on. It'll also copy over your base ROM into the Project. The Project's ROM is the one that is modified anytime you compile.

With those settings configured, it's time to save them so that Basilisk will remember them the next time you launch the program. So...

**[Save Config]**: Click this to save all of your current settings to Basilisk.

Congrats! Your Project is now ready for compiling! When you're ready to compile your Project to your Project's ROM, use the **[Compile Project]** button to compile. Simple, right? Nevertheless, here's the lowdown on what the other buttons do.

## Other Options

**[Open Project]**: Opens the current Project folder in your system's File Explorer, allowing you to get editing quicker.

**[Backup ROM]**: Creates a backup of your Project's current ROM into the Project's backup folder. I'd reccomend clicking this every so often BEFORE you press Compile.

**[Open Unit Maker]**: This opens my experimental UnitMaker GUI that should aid you in the creation of bytestrings for units. For more information, there will be a page talking about how Units work in FE1.




