# The Header
This page will explain all the buttons and options available in the main LAMP editor window.
A lot of the interface will be inaccessible until a project gets loaded.

A properly loaded project window should look similar to this
![](https://i.imgur.com/cLgQsxD.png)

## File
The `File` button will bring up 4 more buttons: `New Project`, `Open Project`, `Save Project` and `Compile Rom`.
Alternatevily to `Open Project` and `Save Project` you can also hit the folder ![](https://i.imgur.com/Zzg4uch.png) and the disk icon ![](https://i.imgur.com/b4H8vd8.png).
To learn more about these buttons go to [Creating a new Project](https://github.com/ConConner/LAMP/wiki/Creating-a-new-project)!

## Options
`Options` brings up two more buttons: `Program Settings` and `Project Settings`.
To learn more about these buttons go to [Settings](https://github.com/ConConner/LAMP/wiki/Settings)!

## View
The `View` button will bring up 3 checkboxes: `Scroll Boundaries`, `Screen Outlines` and `Duplicate Screen Outlines`.
Each of these checkboxes toggles a specific part of the area view in the middle of the main editor window.

(**Note:** a screen is 16x16 tiles or 256x256 pixels in width)
* **Scroll Boundaries** show the direction the camera can travel in for each screen. A scroll boundary at the edge of a screen gets represented by a yellow line and indicates that the camera will not be able to scroll further in that direction. Scroll boundaries can be adjusted in the [Screen Settings](https://github.com/ConConner/LAMP/wiki/Screen-Settings).

* **Screen Outlines** are white lines at all edges of every screen. They allow for more distinction between every screen.

* **Duplicate Screen Outlines** show each reoccuring instance of the currently selected screen. Due to memory limitations, a single area can only have a maximum of 59 **unique** screens. An area, however, is 16x16 screens (256 screens) big. Therefore, screens have to be reused. The duplicate screen outlines indicate a duplicate screen by outlining it with a red square. A screen gets selected by simply hovering over it. The screen that gets used at a specific location in an area can be adjusted in the [Screen Settings](https://github.com/ConConner/LAMP/wiki/Screen-Settings)