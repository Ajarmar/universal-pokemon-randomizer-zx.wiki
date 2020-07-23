## Intro

With v4.0, Universal Pokemon Randomizer ZX now supports randomizing all the mainline Pokemon games on the 3DS. Unlike ROMs on prior consoles, however, 3DS games can come in a variety of formats, and it can be difficult to understand which you need to use. This page will explain the various file formats and how to randomize your games for use on both emulator and real hardware.

## Dumping your games from your 3DS

If you have a 3DS running custom firmware (CFW), you can dump your Pokemon games yourself for use with the randomizer. Depending on whether you own your games physically or digitally, you can follow the following guides from the Citra wiki to dump your games:

* [Dumping Game Cartridges](https://github.com/citra-emu/citra/wiki/Dumping-Game-Cartridges)
* [Dumping Installed Titles](https://github.com/citra-emu/citra/wiki/Dumping-Installed-Titles)

## 3DS game formats

These are the primary formats that you'll see for 3DS games. **So long as your game is decrypted, Universal Pokemon Randomizer ZX can work with all of these!**

* **CCI/3DS** - Short for **C**TR **C**art **I**mage. This is a dump of a game from a cartridge. It very often has the .3ds file extension, since cartridge dumps from the original DS had the .nds extension. The randomizer supports both .3ds and .cci file extensions.
* **CIA** - Short for **C**TR **I**mportable **A**rchive. This is a dump of an installed title, usually purchased from the eShop. Digital games are dumped in this format, and game updates/DLCs are also in this format.
* **CXI** - Short for **C**TR e**X**ecutable **I**mage. You can consider this the "bare minimum" file format, as it contains only what is necessary to execute a program and nothing more. Both CCIs and CIAs *contain* a CXI for a game, along with other things like the game manual and system updates. None of these extras are strictly necessary for running a game, however.

## Changes to saving a ROM when working with 3DS games

If you click on the "Randomize (Save)" button when you've loaded a 3DS game, you'll see the following dialog:

![Image of 3DS output dialog](https://i.imgur.com/GQQh7ja.png)

The "CXI" option will output the game as a single CXI file; this file contains all the information necessary to run the game in an emulator. However, this file is *quite* large (it ranges from 1.67 GB for X/Y to 3.45 GB for Ultra Sun/Ultra Moon), so it can take a while to generate and can be difficult to share with others. The alternative is to create a LayeredFS directory; this is a directory that *only* contains the files necessary to randomize the game. You can think of it as a "patch directory" for the base game. A LayeredFS directory is significantly smaller than an equivalent CXI, and it can be used to run your randomized game both on an emulator and on a real 3DS with CFW.

## Guide for playing your randomized game on a 3DS running CFW

This will walk you through how to randomize a game and play it on your 3DS. This assumes you have a decrypted 3DS game and are running [Luma3DS](https://github.com/LumaTeam/Luma3DS) custom firmware.

1. Open Universal Pokemon Randomizer ZX v4.0 or later
2. Click on the "Open ROM" button and then select your decrypted 3DS game
3. Adjust the settings to your liking
4. Click on the "Randomize (Save)" button and then select "LayeredFS" in the 3DS Output Choice dialog
5. Select the directory on your computer in which you're like to save your LayeredFS directory and hit "Save"
6. Insert your 3DS's SD card into your computer, then navigate to where you saved your LayeredFS directory; you should see a folder whose name consists of sixteen hexadecimal digits which vary depending on the game. Copy this directory and paste it to sdroot:/luma/titles
7. Eject your 3DS's SD card from your computer and insert it back into your 3DS
8. Turn on your 3DS and enter Luma configuration mode (this is usually done by holding Select while pressing Power). Ensure that "Enable game patching" is enabled [like so](https://i.imgur.com/9opQw1A.png), then press Start to save and reboot into the regular 3DS Home Menu.
9. Because Universal Pokemon Randomizer ZX only supports the original v1.0 versions of the games at the time of this writing, you'll need to delete your game updates from your 3DS to ensure the randomizer works properly. To do this, open the Settings app, then select "Data Management". Select the "Nintendo 3DS" tile, then select "Downloadable Content" and find the update data for your desired game. [Here is an example](https://i.imgur.com/rkOaG1l.png) to give you an idea
10. Return to the 3DS Home Menu and select your Pokemon game

## Guide for playing your randomized game on the Citra emulator

This will walk you through how to randomize a game and play it on the Citra emulator. This assumes you have a decrypted 3DS game.

1. Open Universal Pokemon Randomizer ZX v4.0 or later
2. Click on the "Open ROM" button and then select your decrypted 3DS game
3. Adjust the settings to your liking
4. Click on the "Randomize (Save)" button. You can select *either* the "CXI" or "LayeredFS" option in the 3DS Output Choice dialog. The former is easier to work with; the latter is smaller, faster to generate, and allows you to share the LayeredFS directory with your friends playing on real 3DS hardware
5. Because Universal Pokemon Randomizer ZX only supports the original v1.0 versions of the games at the time of this writing, you'll need to delete your game updates from Citra to ensure the randomizer works properly. Unfortunately, there is no streamlined way of doing this in Citra. The best way to do this is to right-click the game in the game list and then select "Open Update Data Location" (if you don't see this option, then you don't have updates installed and can move on). You should be in a directory that ends with 0004000e/XXXXXXXX/content; make a note of what XXXXXXXX is, then go up two directories so you are now in the 0004000e directory. Delete the directory named after what you took note of before, then close and reopen Citra

Assuming you picked the "CXI" option...
6a. In Citra, select File -> Load File..., then load the CXI you created earlier

Assuming you picked the "LayeredFS" option...
6b. In Citra, right-click the game in the game list and select "Open Mods Location"
7b. Navigate to where you saved your LayeredFS directory; you should see a folder whose name consists of sixteen hexadecimal digits which vary depending on the game. Copy what's *within* the LayeredFS directory and paste it in the mod folder that you opened in the last step. You're doing it correctly if you're copying over a "romfs" directory and a file called "code.bin"
8b. Double-click on the game in the game list to load the now-modified game