## How to go to your local player profile ?

Simultaneously press the **windows** key and the **R** key

Write in the Execute tab `%localappdata%/DayZ` then press the **enter** key

![Execute tab](https://i.imgur.com/17Xe0Yw.png)

You should now have the file explorer open with this path `C:\Users\YourWindowsUserName\AppData\Local\DayZ`

Go inside the "Editor" folder (if this folder doesn't exist, create it)

![player profile](https://i.imgur.com/6MBcXkG.png)

You should have a `EditorBrushes.xml` file, this is the config file for the brushes as you probably have already guessed !

![in the editor folder](https://i.imgur.com/9W8EKlG.png)

## How to use the Brush tool ?
Open DayZ Editor ..at the top of the UI (user interface), left click on the `(pinus_young)` per example below.

![DayZ Editor Tool Bar](https://i.imgur.com/5L6D3Sd.png)

The `(pinus_young)` Highlights per pic below, left click the arrows right and left to choose the brush you want.
Select `(Toggle Brush)` option.

![Enable Brush](https://i.imgur.com/kWluZBN.png)

It will then change to show radius and density, adjust both to your preferred amount of each.

![Radius and Density](https://i.imgur.com/AYINNkD.png)

Shown is variations of Brush radius circles, this is your brush area.

![Brush Radius Example](https://i.imgur.com/cIsBju4.png) 

If you want to remove the brush trees, or any map object. 

Choose the `(Delete)` brush and and just move your brush around to delete.

Delete too much ? Edit the DZE file you created and remove the deleted items from the bottom saved file.

## How to create your own Brush ? (or edit a already existing brush)

Open your EditorBrushes.xml file in `(%localappdata%/DayZ/Editor)` with notepad or any text editor most of us use [NotePad++](https://notepad-plus-plus.org/)

![notepad++ view of brushes](https://i.imgur.com/ry2ZZTT.png)

From here the easiest way is to highlight and copy one of the existing brushes already there.
Just space down a line, and paste below the other brush per example.

![Copy and Paste Existing Brush](https://i.imgur.com/TumzLxC.png)

Then in the entry you just copied and pasted, change the name to what ever you want the brush to be called.
I have changed the name here to <Brush name="Wrecks"> 

You can adjust the starting frequency and elevation `(zoffset)` of the brush items by adjusting the values.
More or less, higher and lower.  

Start Up Dayz Editor, place down a few items you want to be in your new brush, save the edit to a file (example brush_wrecks)

![Editor Objects](https://i.imgur.com/T2m0kjR.png)

Then go back to your Editor Files location `(%localappdata%/DayZ/Editor)` open the file brush_wrecks.dze in the file you will see the object names of each item you placed.

![Object Names](https://i.imgur.com/WSmGhos.png)

Copy those names one by one, and replace them in the brush you copied. 

![copy and paste](https://i.imgur.com/sFtw7TS.png)

I added the `(frequency)` and `(zoffset)` at the end .. 
copy the code from one of the others listed, if the object floats above the ground or sinks in.
Adjust those values until you are happy with it, by saving the brush, open the editor, and testing the brush.
If it needs more adjustment, open the file and test again.

(Image Below Testing "Wrecks" Brush)

![Testing Brush Created](https://i.imgur.com/stwwpwb.png)



