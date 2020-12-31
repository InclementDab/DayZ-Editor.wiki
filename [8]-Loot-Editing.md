## How to go to your local player profile?

Simultaneously press the **Windows** key and the **R** key

Write in the Execute tab `%localappdata%/DayZ` then press the **enter** key

![Execute tab](https://i.imgur.com/Ieddpgw.png)

You should now have the file explorer open with this path `C:\Users\YourWindowsUserName\AppData\Local\DayZ`

Go inside the "Editor" folder (if this folder doesn't exist, create it)

![player profile](https://i.imgur.com/6MBcXkG.png)

You should have a `MapGroupProto.xml` file, this is the config file for the Building loot spawn locations config !

![in the editor folder](https://i.imgur.com/mBQyxg9.png)

## How to create your own Loot Spawn?

The buildings you want loot in... find the name of the building. Right click on building select properties will show the object name, then go to the list of building on the right side, search for the building, either part or all of the name.

![edit loot spawns](https://i.imgur.com/bHSdgXy.jpg)

Once you have found the correct building right click on it and select _**edit loot spawns**_. 

You will then be teleported into the ocean with the building (relax, its temporary) At this point double click anywhere in or on the building you with to have loot spawn. ..moving the circle to exact spot you want.

![loot positions](https://i.imgur.com/R9p5Mn1.jpg)

One circle for every possible loot spawn position. Once you are happy with spawn location .. press esc. You will then be back in your map edit.

## How to use the Loot Editing tool?

Upon leaving the loot editor `(Escape)` your clipboard will be populated with all of the positions of the loot spawns (For That Building).
Open a new notepad ++ page and paste that building loot info into it, drop down a couple lines and paste in the next building you edit or add loot to.
Has to be done one building at a time.. or you will loose the data from the last one.
You can use this data to add loot spawns to your mapgroupproto.xml  (eventually, this will be swapped out with automated XML exporting)

## How to make loot spawn on your server ?

Now that you have the new loot spawn positions, you will want loot spawning your server with map edits and the new loot locations. 

There are two ways to do this, `(first)` = if your using our mod [Editor Loader](https://steamcommunity.com/sharedfiles/filedetails/?id=2276010135) you will need to add this code to your init.c located in mpmissions/dayzOffline.yourmapname.

Open the file with notepad ++ go down the page to right below `//INIT ECONOMY` section `(see example)`

![editor loader initc](https://i.imgur.com/udiAdTY.png)

Now that you have added that and saved the file, restart your server.

Go to `(storage_1)` inside the same mission folder, then `(export)` copy the mapgrouppos.xml it generates there .. replace it in your mission folder .. comment out //EditorLoaderModule.ExportLootData = true;

Save file .. restart server .. and loot will start spawning in the buildings you added.

If you are using Namalsk [Click Here for Picture](https://i.imgur.com/70NO7kD.png) on location to place //EditorLoaderModule.ExportLootData = true; for editor loader mod 

`(Second method)` if your adding map edits to init.c and _**not**_ using the editor loader mod see bottom of this page [How to add map edit to init.c](https://github.com/InclementDab/DayZ-Editor/wiki/How-to-add-map-edit-to-init.c)