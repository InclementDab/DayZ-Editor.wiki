We strongly recommend you use notepad ++ to edit any game files.
If you don't have it .. get it here [https://notepad-plus-plus.org/](https://notepad-plus-plus.org/)

Adding your map edit via init.c is really pretty easy to do. See the step by step instructions below.

Export your map edit to init.c give it a name.. then go to your `(%localappdata%/DayZ/Editor)`
Open the file you just created .. then open your init.c in your `(\mpmissions\dayzOffline.chernarusplus)` folder.

This is what it looks like before any changes

![Your init.c pre-changes](https://i.imgur.com/I7X2I62.png)

Now as pictured , add a space above the text void main()

![Line above main void](https://i.imgur.com/yQsVqPg.png)

Next copy and paste your the top portion of the init.c code that you exported from dayz editor, in that space you just created... (see image)

![add objects](https://i.imgur.com/5mO5PUJ.png)

Ok .. now for the objects you placed on the map ..below void main (see image)

![adding objects](https://i.imgur.com/yuMuS13.png)


