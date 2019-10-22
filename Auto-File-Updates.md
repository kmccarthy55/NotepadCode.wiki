# Auto File Updates
This feature allows for groups that use notepadcode to have a repository for DragAndDrop and HL7 Parsing details on github to auto update on users systems when started. It will only update files that are in the .zip it will not remove any custom files created by users

Go to Settings->Update Setting to open up the window that allows configuration.

## Under the Tab DragAndDrop Updater
This allows for a repository to be used for DragAndDrop and to auto push to other users when updated on github

REQUIRED FIELDS

Folder Name: This is where uses can have DragAndDrop folder auto update. Three items needed to setup is the Folder Name in the <User Document Folder>/Notepadcode/DragAndDrop

Download URL: The raw Location on github to the .zip file containing the files

Version URL: the raw Location on github that goes to the Version.txt file.

Everytime notepad is started up it will check and see if there is an update for that folder and then download and unzip it in the proper location.

## HL7 Parser Detail Updater
This allows for a repository to be used for HL7 Parser Detail and to auto push to other users when updated on github. 

REQUIRED FIELDS

Version Location: The raw location on github to the Version.txt

Download Location: The raw location on github to the .zip folder containing the files.