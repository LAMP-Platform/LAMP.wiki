# Creating a new project
A project folder is essential for all LAMP projects. It will contain all the important data from the Metroid 2 ROM.
LAMP does not do any modifications to your Metroid 2 ROM, it will compile all the changes from the project files into a new ROM.
Because of this, it is only required to have a single copy of a Metroid 2 ROM, rather than making a dedicated copy for each hack.

## First launch
After launching the program it will show the following window:

![](https://i.imgur.com/Y5yRqLz.png)

If this is the first time launching LAMP, you will not have any recent projects under the `Recent` or `Pinned` tab.  
However, if you already created or loaded projects, they will be listed here in the order of last used. You can click on the pin button of a project and pin it to the `Pinned` tab.

You can create a new project by clicking `Create a new Project`.
If this is your first time creating a new project it will give you the following warning:

![](https://i.imgur.com/2FelqOm.png)

## Selecting the ROM
After the warning, the program will open the [[Program Settings|Settings#program-settings]], which allow you to select a Metroid 2: Return of Samus ROM.
This window can also be found under `Open Program Settings` on the Recent files screen or `Options -> Program Settings` if a project is already loaded.

![](https://i.imgur.com/E5tDVZh.png)

For more information on the Program and Project Settings see [[Settings]].

It is reccommended that you choose a path to an unmodified ROM. If you want to create a Project from the base of a ROMHack, you should still create the project with a vanilla ROM as a base and then set a [[project specific ROM in the project settings|Settings#project-specific-rom]].  
An unmodified Metroid 2: Return of Samus ROM should have the following Checksum: `SHA1: 74A2FAD86B9A4C013149B1E214BC4600EFB1066D`!

## The project folder
After the ROM is selected you can click `Create a new Project` again. This time it will ask for a project name and location.  
**IMPORTANT** the location you choose in the file dialog will be the root of your project. A project consists of multiple folders and a project file. If you create a project in the same directory as an already existing project, it will overwrite all the project specific data!  
After selecting the name and location the folder structure should look like this:
```
My First Project   |  User created
|_ Custom          |  LAMP Created
|_ Data            |  LAMP Created
|_ ProjectName.m2  |  LAMP Created
```

The project is now created. After creation, LAMP will automatically load that project. The Window should now be populated with a lot of selections and views.

# Opening a Project
Select `Open an existing Project file` and select the .m2 file of your project. Alternatively you can also drag and drop the .m2 file into the LAMP main window.  
If you already have a project loaded you need to select `File -> Open Project`.

The program may display the warning:

![](https://i.imgur.com/Gk2DxQE.png)

For that warning see [[Selecting the ROM|Creating-a-new-project#selecting-the-rom]]!

# Saving a Project
Select `File > Save Project`. LAMP will save the current changes of your Project to the same directory as the project is loaded from!