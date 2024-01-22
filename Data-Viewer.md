**The Data Viewer has become quite obsolete in the recent versions of LAMP.**  

It is used to read and display binary data straight from the currently loaded ROM, which would either be the [[vanilla base ROM|Settings#rom-path]] or the [[project specific ROM|settings#project-specific-rom]]. This tool is back from the time where LAMP still made changes directly to the ROM instead of writing to dedicated project folders. Therefore, it was sometimes helpful to see what kind of data got applied at which offset.  
These days, this tool will only show the unmodified data from the currently loaded ROM.

Once you open the tool it should look similar to this:

![](https://i.imgur.com/PdZhGzI.png)

To load data, input the start offset in the `Offset` box and the amount of bytes to load in the `Length` box and press the `View` button.  
As with every input in LAMP, the `Offset` box will accept direct offsets as well as bank offsets.

Clicking `View` will populate the `Data` box:

![](https://i.imgur.com/tE6Vh3Z.png)

Despite inputting an offset, the offsets in the data view will start at $00, so the actual address you are looking at is: "`Offset` + `Data Offset` + `Index of byte from current line`".

On the right side of the `Data` box an ASCII representation of the loaded data will be displayed.