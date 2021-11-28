## Console Users.
**DayZ Editor can be used to make Object Spawner .jsons that work with console builds. You must not load the mod BuilderItems. Placing objects from this mod will not work for you because the mod is not available on consoles. Ignoring this mod will streamline your process.**

# Getting Started
**WARNING - DayZ Editor is to be ran offline, not on your server. Client Only**

Start by selecting a Map, by Default Cheranrus. You can load other maps i.e. DeerIsle etc. In the list of mods it will allow you to make edits on any other map you have.

The editor will spawn you in with your character, There will be an Overwhelming UI, but do not worry.

Your character will be below you. If you press ( home ) you will swap to your character, home again will swap to the camera.

You can fly anywhere on the map, by pressing wsad, or you can press M for map view. Move the map to where you want to go and press middle mouse button to teleport your camera to that spot on the map. Pressing esc will take you back to the map editor mode.
 
To spawn your character to your new location press T while looking at the ground, or inside the map view

The left side of the UI is the area that displays all the items and objects available in DayZ along with other modded items that are buildable ie. (@BuilderItems). 
Use the Searchbar in the top left to filter the shown objects ie cans, pipes, walls, rocks, land. It will then display anything with that word in the name that is available.

The right side of the screen displays items and objects that you have already placed.

**Pro Tip** _- Objects placed can be locked to keep from bumping or accidently deleting. Pressing L will lock any selected object(s) temporarily._

## Magnet mode
Toggeling Magnet Mode (CTRL+1). changes how objects are placed. When normally placing objects they will be level no matter what surface they're being placed on. With Magnet Mode on objects will automatically rotate its X and Z axis to lay flat on the terrain.  

## Grounding Mode
Toggeling Ground Mode (CTRL+2) enables you to keep the objects position above the terrain using an offset. While Ground Mode is on you can move objects without worrying about its height changing relative to the terrains height.

## Collision Mode
Toggeling Collision Mode(CTRL+4) enables collision between objects in the editor. This is good for ensuring objects such as buildings etc do not clip into each other. It is also useful for placing items onto furniture like tables and chairs etc.

## Multi Spawning
By holding down Left Shift while spawning items will create multiples of that item. 

## Edit Properties
To open the properties menu right click the chosen object to edit the object properties, Ctrl+T, or double click the purple selection square for that object. The properties tab allows you to edit Translation, Rotation on all axis, and Scale.

When editing properties, you can use scroll wheel to change properties in steps. Holding shift or alt while scrolling will increase or decrease the step distances. You can manually type the desired property aswell.

[NOTE, Object scale will be reset once the object is moved from its position, and does not work on servers. Pending BI fixes for server usage.]

## Rotate objects
Select the item you want to rotate. Click the purple square for the object. Then hold shift key and move mouse left and right.

## Undo and Redo
Click the Undo(Ctrl+Z) or Redo(Ctrl+Y) buttons on the upper toolbar.
 
## Cut, Copy and Paste
Select all objects you want to Cut, Copy or Paste. Cut(Ctrl+X), Copy(Ctrl+C) and Paste(Ctrl+V) tools.
The Cut, Copy and Paste tools can adhere to the Grounding mode.


## File:

#### All file locations are inside `Documents\DayZ\Editor\` folder. (Note this has been moved as of DayZ 1.13)

### Save
The save option opens up a window for you to name and save your file. The saved files can be found inside your Profiles folder on your PC.

### Open
Used for opening up your saved files [THIS WILL DELETE WHATEVER UNSAVED OBJECTS ARE IN YOUR MAP] 

### Import
Allows you to import Map files in either init.c, VPP, .map, Terrain Editor, or Community Offline Mode (COM). 

### Export
Allows you to export Map files in either init.c, VPP, .map, Terrain Editor, or Community Offline Mode (COM). 


## View:

### Dump Camera
Copys camera info to clipboard.

### Camera Editor
Allows you to edit the cameras properties ie. Speed, FOV, Blur effects ect.


## Editor:

### Reload UI
Warning, this will remove all placed objects from the right object list panel. Save before reloading, then re open the file.

### Reload Brushes
Editing the brush xml then reloading will update the brush options.

### Environment
Allows editing of Time and Weathering of the Environment