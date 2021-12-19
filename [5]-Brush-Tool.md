## How to use the Brush tool ?
The Brush tool is located near the top of the UI (user interface). Left click on the `(pinus_young)`.

![DayZ Editor Tool Bar](https://cdn.discordapp.com/attachments/863178638216134676/863262844757344306/unknown.png)

The `(pinus_young)` Highlights, now left click the arrows right or left to choose the brush you want to use.

Once toggled on radius and density options will appear. And a green circular tool will replace your mouse cursor.

![Radius and Density](https://cdn.discordapp.com/attachments/863178638216134676/863263195556479006/unknown.png)

If you want to remove the brush trees, or any map object. 

Choose the `(Delete)` brush to delete objects.

If you have accidentally deleted objects. The Undo and Redo shortcuts work with deletions. Alternatively you can open the .dze file in a text editor, then remove all deleted objects inside the Deleted Objects section of the file.

## How to create your own Brush ? (or edit a already existing brush)

Open your EditorBrushes.xml file in `(Documents\DayZ\Editor)` with notepad or any text editor.

From here the easiest way is to highlight and copy paste one of the existing brushes.

Then in the entry you just copied and pasted, change the name to what ever you want the brush to be called.

You can adjust the starting frequency and elevation `(zoffset)` of the brush items by adjusting the values. Values too low, or too far into the negatives may put the object under the map.

Start Dayz Editor, place down a few items you want to be in your new brush. Then save the edit to a file (Uncheck binarize only if using to make a new brush. Or just open the backupdze) (example Wood_debris)

![Editor Objects](https://cdn.discordapp.com/attachments/863178638216134676/922068726797447198/unknown.png)

Then go back to your Editor Files location `(Documents\DayZ\Editor)` open the file Wood_debris.dze in the file you will see the object names of each item you placed.

![Object Names](https://i.imgur.com/Esc7dQT.png) 

Copy the class names one by one, and replace them in the brush you copied.
I added the `(frequency)` and `(zoffset)` at the end.

![copy and paste](https://i.imgur.com/QtmeDR2.png)

Adjust any values until you are happy with it by saving the brush. Open the editor and test the brush.
If it needs more adjustments. Make any edits to the brush then use Editor > Reload Brushes.

(Image Below Testing "Wood_debris" Brush. (by Boba Fetish - Wood Debris.))

![Testing Brush Created](https://cdn.discordapp.com/attachments/772998806694395934/850651402715791370/20210605011931_1.jpg)

The DayZ Editor Discord has a channel specifically used to share brushes with others in the community. Share-Brushes Channel. https://discord.gg/BAYvqPTmwA) 