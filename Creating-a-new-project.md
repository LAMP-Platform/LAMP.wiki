# Creating a new project
A project folder is essential for LAMP. It will contain all the important data from the Metroid 2 ROM.
LAMP does not do any modifications to your Metroid 2 ROM, it will compile all the changes from the project files into a new ROM.
Because of this, it is only required to have one copy of a Metroid 2 ROM, rather than making a dedicated copy for each hack.

## First launch
After launching the program it will show a window like this

![](https://i.imgur.com/K3MyzGp.png)

You can create a new project by selecting `File > New Project`.
If this is your first time creating a new project it will give you the warning:

![](https://i.imgur.com/Gk2DxQE.png)

## Selecting the ROM
After the warning, the program will open the Program Settings, which allows you to select a Metroid 2: Return of Samus ROM.
This window can also be found under `Options > Program Settings`.

![](https://i.imgur.com/xs8LDHb.png)

For more info on the Program Settings see [Settings](https://github.com/ConConner/LAMP/wiki/Settings#program-settings).

It is reccommended that you choose a path to an unmodified ROM. While the editor should be able to load most of the current ROMHacks available for Metroid 2, it is uncertain if that will change with future releases. If a particular ROMHack moves any location of data, then the hack will not be loadeable.
An unmodified Metroid 2: Return of Samus ROM should have the following Checksum: `SHA1: 74A2FAD86B9A4C013149B1E214BC4600EFB1066D`!

## The project folder
After the ROM is selected you can click `New Project` again. This time it will ask for a project name and location. **IMPORTANT**, the selected location will be the root for all the project folders. It is reccommended that you create a dedicated folder for each project, otherwise LAMP will overwrite the existing folders with matching names. After selecting the name and location the folder structure should look like this:

![](https://i.imgur.com/OJlSXg7.png)

The project is now created. After creation, LAMP will automatically load that project. The Window should now be populated with a lot of selections and views.

# Opening a Project
Select `File > Open Project` and select the .m2 file of your project. Alternatively you can also drag and drop the .m2 file into the LAMP main window.

The program may display the warning:

![](https://i.imgur.com/Gk2DxQE.png)

For that warning see [Selecting the ROM](https://github.com/ConConner/LAMP/wiki/Creating-a-new-project#selecting-the-rom)!

# Saving a Project
Select `File > Save Project`. LAMP will save the current changes of your Project to the same directory as the project is loaded from!