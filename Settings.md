# Program Settings

The Program Settings are universal to LAMP. They are applied in every Project that you load.

Program Settings are usually saved under `C:\Users\User\AppData\Local\LAMP`.

You can open the Program Settings by clicking on `Open the Program Settings` on the Recent files screen or selecting
`Options -> Program Settings` if a project is already loaded.
Opening the Program Settings will show the following window:

![](https://i.imgur.com/E5tDVZh.png)

### ROM Path
LAMP does not do any modifications to your Metroid 2 ROM, it will compile all the changes from the project files into a new ROM. Because of this, it is only required to have one copy of a Metroid 2 ROM, rather than making a dedicated copy for each hack. `ROM Path` is the Path where LAMP will look for the Metroid 2: Return of Samus ROM.

It is reccommended that you choose a path to an unmodified ROM. If you want to create a Project from the base of a ROMHack, you should still create the project with a vanilla ROM as a base and then set a [[project specific ROM in the project settings|Settings#project-specific-rom]].  
An unmodified Metroid 2: Return of Samus ROM should have the following Checksum: `SHA1: 74A2FAD86B9A4C013149B1E214BC4600EFB1066D`!

### HEX Indicator
As with a lot of ROM Hacking tools, LAMP will display most of it's numbers in [Hexadecimal](https://en.wikipedia.org/wiki/Hexadecimal) (HEX).
It is common to denote a HEX number with a pre- or suffix. With the HEX Indicator setting LAMP allows you to choose one of the three most common HEX indicators or none at all if preferred. Having no HEX indicator allows for more visual space for numbers but may lead to confusion between HEX and Decimal (DEC) numbers.

### Offset Style
Because of the Game Boy's hardware design, all ROM data must have addresses between `0x0000` and `0x7FFF`. To allow for more data being reached, Metroid 2 uses a [Memory Bank Controller](https://b13rg.github.io/Gameboy-Bank-Switching/), which hardcodes bank 0 to the address range of `0x0000` to `0x3FFF` (so it is always loaded), and allows another bank to be swapped into the address range of `0x4000` to `0x7FFF`. A bank can be thought of as a big bundle of data that can be swapped in and out.

When adressing specific memory locations the Editor allows you to choose which display style you prefer:

- "Split Banks and Offsets" will show the Bank number first and then the internal Bank offset. Example: `0x8, 0x69BC`.
- "Use direct Offsets" will show a direct offset as if the banks are all laid out after each other. Example `229BC`.

**IMPORTANT**: Both the HEX Indicator and the Offset Style are purely for the visual representation from the Editor. It does not matter what indicator you use for HEX numbers. **Every** number will be interpreted as hexadecimal. If two numbers get seperated by a comma, colon or semicolon it will be interpreted as `Bank, Offset` (Note: Not every input field allows for Banks. Usually this happens when you input something like a damage value and not a memory location!). After applying the change or reloading the window the values will automatically be formatted to the chosen preference.

### Compilation
Since LAMP released there has been a [full disassembly of Metroid II: Return of Samus](https://github.com/alex-west/M2RoS). This disassembly made it easier than ever to make direct code changes in the game. A downside of these changes are, that data gets moved around in the ROM and LAMP cannot detect these changes. Since LAMP will always take precedence over the data in the ROM, it will overwrite data at locations where it should not do. 

![](https://i.imgur.com/lZaXFVI.png)

This menu allows you to choose which changes LAMP will compile into the final ROM. However, this obviously means that those changes will not be available in the final hack. If, for example, you already edited a lot of area data and do not want to keep that out of the hack, you should instead change the [[location it is compiled to|Settings#compiling]].

# Project Settings

Unlike the Program Settings, the Project Settings are individual to each project and get saved in the `ProjectName.m2` file.

Opening the Project Settings will show this window

![](https://i.imgur.com/nwnXX6c.png)

### Project Specific ROM
LAMP uses a vanilla Metroid II: Return of Samus ROM to compile it's changes onto. However, this comes with a drawback. Every change that is supposed to end up on the final ROM has to be made and exist within LAMP. This is not possible for certain things though. Especially when dealing with custom code, LAMP has no way of adding it to it's project files.  
Therefore, under the Project Settings, you can find an input box for a path to a secondary Metroid II: Return of Samus ROM. To select a ROM, either paste the full path to it into the text box or click on the button next to it.  

Alternatively, you can also input a relative path to the ROM. The root of the path will be the directory of your project file.  
Example: Let this be the file layout of your system: 
```
M2 Hacking
|_ M2RoS.gb
|_ LAMP Projects
   |_ My first M2 Hack
   |_ Another Test Hack
```  
If the current open Project is 'My first M2 Hack' The relative path to the `M2RoS.gb` ROM would then be: `..\..\M2RoS.gb`.

As with everything in the Project Settings, this ROM will only be selected for the current project. If a ROM is selected, it will take precedence over the vanilla ROM defined in the [[Program Settings|Settings#ROM-path]] when LAMP is reading data or compiling the final ROM. 

### Disassembly
A different alternative would be to supply the path to an instance of the [M2RoS Disassembly](https://github.com/alex-west/M2RoS). By doing so, LAMP will  use the output ROM from the disassembly, which takes precedence over the vanilla ROM defined in the [[Program Settings|Settings#ROM-path]] reading data or compiling the final ROM. It expects the ROM at the path `DISASSEMBLYPATH\out\M2RoS.gb`. If LAMP does not find a ROM at that location, it will load the  vanilla ROM, defined in the [[Program Settings|Settings#ROM-path]].  

By checking `Build assembly before compiling` LAMP will build the current state of the assembly files before using the ROM as a base. **IMPORTANT**:
A `build.bat` file has to be present in the root of the path for this option to be enabled.  
**Note**: LAMP will just execute the `build.bat`. The contents can be defined by the user.

Before compiling, LAMP will check if a symbol file exists at the path `DISASSEMBLYPATH\out\M2RoS.sym`. If it does, LAMP can use the links written in that symbol file as offsets when compiling the ROM. This way adding or removing instructions from the disassembly does not affect LAMP's ability to compile the ROM and the result won't be broken, if data got moved.

### Tileset Usage
LAMP allows the user to define [[Tilesets]]. If "Use direct graphical Offsets if possible" is checked, the game will ignore the defined Tilesets and use a direct offsets to graphics instead. Given the circumstance you might also need to manually select the correct metatile table, collision table and solidity indices. Checking "Use Tilesets if possible" will make the editor try and replace all these direct offsets with a Tileset reference. Due to the program still being in development some memory offsets may not get replaced with a Tileset selector. Some windows need to be reopened to update the interface.

### Default Tile
Whenever LAMP clears a tile based display, like under the [[Main Window|Main-Window#Clear]], it will use the tile ID set by this box.

### Compiling
Metroid 2 stores objects in sets per screen. Due to the way it loads objects the game expects each empty screen to point to a unique empty set. Checking  `Optimise Object Data` optimises the used memory space by only storing one empty set and pointing to that set for each empty screen. Overall this allows for a lot more objects than in the original game and better memory usage. Unfortunately, the game will not load the objects correctly unless the object loading code is slightly modified, this can be done manually or by checking `Fix vertical Object loading`.

If a path is given to a [M2RoS Disassembly](https://github.com/alex-west/M2RoS) at the [[Disassembly Path|Settings#Disassembly]] and a `build.bat` file exists at the given path the option to build that M2RoS Disassembly before compiling the ROM will be given. LAMP will execute the `build.bat` file, which can be modified to have the contents that the user desires.