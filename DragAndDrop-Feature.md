Allow text to be saved and easily accessible to have added to file.

## Creating DragAndDrop File
To use DragAndDrop feature one needs to have a file for it to work. This sub will go over how to create the file. 

To create the file the application NotepadCode has a GUI for the users to use to allow it to be a easy process.
1. Menu->Settings->Drag And Drop Editor This will open the window that will be used to create the xml files that are used.
2. From this window you can create new or modify existing DragAndDrop files. Once the window is open you can go straight into creating a new one. But if you have already started working on one or have one open click new to start a new one.
3. "Add Root" is used to create a parent Node which is the Parent. You must click on it first to start creating the files. Once you do you will see a node get created in the treeView. Click on it to enable editing.
4. Once you select a node you will be able to change the name that shows in the TreeView and to add any text you would like to. Do note when the system reads nodes if it has a parent and that node has text it will prepend it to the text of the selected node.
5. To add a child you must be selected on a node and then click "Add Child" and it will be created.
6. When you are ready to save you just need to select Save and pick a name. It will auto make it a .xml file.

## Where to Place DragAndDrop Files
For the system to read the files correctly they must be placed into a certain location on ones computer. Once NotepadCode has been installed and Started one time it will create a folder under the users Document folder. From there you will see a folder called notepadCode->DragAndDrop from here you need to create a subfolder inside DragAndDrop This subFolder text will show up in the application and subFolder are used to organize DragAndDrop xml files. Once the subfolder is in place simply place the xml files into it. The Application will be able to pick up any new xml files if it is in a subfolder that already exsited when the application was opened. But if the subfolder is new then one must close the application and reopen and they will see the change.

## Using DragAndDrop
Once everything is setup you can open your application. Navigate to View->DragAndDrop->subFolder and select the one you want. From there the DragAndDrop window will come up on the left hand side. You will get a list of all the Items you have in the folder and you just need to click on the one you want to open. Note that it can take a few seconds for some to load depending on the size of the item. 

Once the TreeView is loaded you are good to go. Simply navigate to the text you want to copy in the Treeview and double click on the node and the text will go to your file in the location of the cursor in the text editor 

## Auto Update DragAndDrop from Repository