## How to use the Brush tool ?
The Brush tool is located near the top of the UI (user interface). Left click on the `(pinus_young)`.

![DayZ Editor Tool Bar](https://i.imgur.com/5L6D3Sd.png)

The `(pinus_young)` Highlights, now left click the arrows right or left to choose the brush you want to use.

![Enable Brush](https://i.imgur.com/kWluZBN.png)

Once toggled on radius and density options will appear. And a green circular tool will replace your mouse cursor.

![Radius and Density](https://i.imgur.com/AYINNkD.png)

If you want to remove the brush trees, or any map object. 

Choose the `(Delete)` brush to delete objects.

If you have saved accidentally deleted objects. Open the .dze file in a text editor, then remove all deleted objects inside the Deleted Objects section of the file.

## How to create your own Brush ? (or edit a already existing brush)

Open your EditorBrushes.xml file in `(%localappdata%/DayZ/Editor)` with notepad or any text editor.

From here the easiest way is to highlight and copy paste one of the existing brushes already there.

Then in the entry you just copied and pasted, change the name to what ever you want the brush to be called.

You can adjust the starting frequency and elevation `(zoffset)` of the brush items by adjusting the values.  

Start Up Dayz Editor, place down a few items you want to be in your new brush, save the edit to a file (example brush_wrecks)

![Editor Objects](https://i.imgur.com/T2m0kjR.png)

Then go back to your Editor Files location `(%localappdata%/DayZ/Editor)` open the file brush_wrecks.dze in the file you will see the object names of each item you placed.

![Object Names](https://i.imgur.com/WSmGhos.png)

Copy those names one by one, and replace them in the brush you copied. 
I added the `(frequency)` and `(zoffset)` at the end. 
![copy and paste](https://i.imgur.com/sFtw7TS.png)

Adjust those values until you are happy with it by saving the brush. Open the editor and test the brush.
If it needs more adjustments. Open the file and test again.

(Image Below Testing "Wrecks" Brush)

![Testing Brush Created](https://i.imgur.com/stwwpwb.png)



