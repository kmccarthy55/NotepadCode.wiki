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






## How to use in NotepadCode