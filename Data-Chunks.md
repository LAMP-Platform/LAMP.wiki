# Data Chunks
LAMP does not modify the ROM directly. It stores all the user changes in multiple Project Files. Sometimes, however, LAMP can make binary changes that cannot be saved in a special Data Structure. This is where Data Chunks come into play. They are small chunks of raw binary data, which will have reading priority over the base ROM.

This is especially useful when LAMP is reading the tile graphics from the ROM. If any changes are done to the graphics through LAMP's built in Graphics Editor, it will save those changes as a Data Chunk. This Data Chunk will then always have reading priority over the ROM, which means that when LAMP tries to read the graphics again, it will read the changed graphics and not the unmodified version from the ROM.

***Unfinished***