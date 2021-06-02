## DayZ Editor Loader a mod that will automatically load *.dze files on server start. 
[DayZ Editor Loader](https://steamcommunity.com/sharedfiles/filedetails/?id=2276010135)
 can be a server sided mod only if you do not have any baked map deletions. Baked objects are any objects on the map that were placed by the Maps creators. Add the mod @dayz editor loader to your server startup. Be sure you have the required mods installed aswell -mod=@CF;@DayZ Editor Loader;@BuilderItems ect.

Instructions:
1) Load the mod on your server, this will generated a folder called "EditorFiles" in your Server Profile directory
2) Drag your .dze files into this folder (you can find them in your profiles/Editor folder of your client when saving files with DayZ Editor.)
3) Run server!

**File Export Types**

**init.c**
> - Allows Object Placement
> - Allows loot to be spawned
> - Does not allow object deletion

**DayZ Editor Loader** (*.DZE - DayZ Editor default)
> - Allows Object placement
> - Allows loot to be spawned
> - Allows object deletion

**VPP / Expansion**
> - Allows Object placement
> - Does not allow loot to be spawned
> - Does not allow object deletion

## Other ways to Export

On the top left corner of your screen go to **File** > **Export** and then select the correct format you wish to export.

![export tab](https://i.imgur.com/xkTfRZY.png)

Then enter the name of your file and click on **Export**.

![exporting](https://i.imgur.com/Vuxcyem.png)

These files will export to your **DayZ Profiles** folder (as shown below)

![Finished exporting](https://i.imgur.com/isc6RcV.png)

## How do I access my profiles folder?

Your profiles folder can be defined in the launcher to a custom directory, but if you have not defined it, follow these steps:

Simultaneously press the **windows** key and the **R** key

Write in the Execute tab `%localappdata%/DayZ` then press the **enter** key

![Execute tab](https://i.imgur.com/17Xe0Yw.png)

You should now have the file explorer open with this path `C:\Users\YourWindowsUserName\AppData\Local\DayZ`

Go inside the "Editor" folder

![player profile](https://i.imgur.com/6MBcXkG.png)

Your exported mapping should be inside this folder among other files like the EditorBrush.xml for example.

![in the editor folder](https://i.imgur.com/yNsbQzI.png)