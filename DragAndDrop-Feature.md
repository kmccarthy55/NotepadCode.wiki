Allow text to be saved and easily accessible to have added to file.

## Create XML to be read by DragAndDrop
For DragAndDrop to read the XML it needs to be formatted in a special way.
* The root Element needs to be called DragAndDrop.
* Child Elements that are used are Group, Item and Code.
* Group elements can have Group, Item and Code elements inside.
* Item Elements can only have Code Elements inside
* Code Elements can not have any elements inside of it.
* Each of the Elements will need to have an Attribute of "Name" and the text you would like for the application to display 

example:

![](https://github.com/kmccarthy55/NotepadCode/raw/master/Wiki%20Images/DragAndDrop_XMLExample.PNG)

![](https://github.com/kmccarthy55/NotepadCode/raw/master/Wiki%20Images/DragAndDrop_ApplicationExample.PNG)

Code Elements if placed in a parent of a Group or Item will have their Code Element Text appended to the front of the selected node when used in the application. Simply remove those elements from any parents to prevent it from appending to the rest of the text.

## File Placement
For the application to read the DragAndDrop files you will need to have them saved as .xml files. As well as place them in a special folder that is created on your desktop the first time the application is ran. It creates a folder in your Document folder called NotepadCode inside of there you will find a folder called DragAndDrop. For it to show up for the application you will need to place a sub folder in that DragAndDrop folder. You can name the folder what you want just note it will show up in your application under View->DragAndDrop as a dropdown item. You can have multiple sub folders inside the DragAndDrop folder. Anytime you make a change you should restart your application if it is running to see the new changes

## Using DragAndDrop
Once everything is setup you can open your application. Navigate to View->DragAndDrop->subFolder and select the one you want. From there the DragAndDrop window will come up on the left hand side. You will get a list of all the Items you have in the folder and you just need to click on the one you want to open. Note that it can take a few seconds for some to load depending on the size of the item. 

Once the TreeView is loaded you are good to go. Simply navigate to the text you want to copy in the Treeview and double click on the node and the text will go to your file in the location of the cursor in the text editor 

## How to use in NotepadCode