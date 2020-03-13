# NotepadCode Guide

Is a Free Software for anyone to use.


## Version Control
### 1.0.4.0
* Helps Fix Max Screen on computers with Multiple Screens
* Recreate DragAndDrop to allow faster processing

### 1.0.5.0
* When Closing application or form will prompt to save
* New file will not be auto generated if file is being opened
* Find and Replace will auto go to text as well as pressing enter will trigger search
* Unsaved work will be stored in temp file and reloaded on next launch as well as files that were opened
* Detect Language based on extension
* Ignore capitalization for highlighting trigger words
* Default file type to .txt when saving a new file

### 1.0.6.0
* Application now allows to save window size on close. To have default open on Window must open on that window
* Maximize function has been altered to help prevent bugs
* Save new file has been altered to prevent bug
* Opening file has been altered to prevent bug on startup
* double click word will highlight and also highlight else were in file it exits
* Indent indicator line has been added if using a language highlighting
* Auto indent added. Works by looking at previous lines indenting Can be turned on in user Preference
* Ability to view words in Language by clicking on the text next to the color that is selected for that group

### 1.0.7.0
* Application will now check to see if file has been modified before asking if you would like to close after a style has been added to the text.
* HL7 Parsing has been added. It can be found under the View Menu Button. Hit Refresh and it will load the current Text in the text editor.
* Line numbers has been modified to help with it cutting off some numbers.

### 1.0.8.0
* Code removed for Dark theme title bar. Was causing issues with Max Screen mode on some computers.
* Tab Control double click in non tab area will create a new tab.
* Trigger 6 Now is a Wild card so as long as a word has a part of what is indicated in Trigger 6 it will get that highlight.

### 1.0.9.0
* Compare Text Overhaul
* Auto save to temp file ever 5 min. Only if it is a file that is new and not been saved.

### 1.0.10.0
* Added GUI for DragAndDrop creation. Under Menu Settings->Drag And Drop Editor. This will allow users to modify and or create new DragAndDrop files for their own personal use
* Added Language creation and Export can be found under Menu Setting->Preference under the Language Preference Setting.
* Added Language Default Colors
* Added Language Color Preview
* When closing tab it will now go to the left tab by default instead of the very first tab.

### 1.0.11.0
* Character Panel Been added just like how it is in Notepad++
* Can now open a second NotepadCode Window from inside the application
* Can allow files to be dragged into the application
* allow multi select in open file dialog

### 1.0.12.0
* Fixed closing of Tabs when pressing the X on it. Was previously closing wrong tab

### 1.0.13.0
* Fixes Auto save. if application was closed before Auto back save had saved the current opened files it would once on boot up of application re-open the files
* HL7 Parsing Detail. This allows the application to process and display information for HL7 fields such as field name and extra items
* Repository Auto Updates Allows github to be used to auto update items like DragAndDrop and HL7 Parsing Details.

### 1.0.14.0
* Fixes issue on first bootup getting error about folder not exisiting
* Fixes issue where if a file does not have a ext a error message pops up

### 1.0.15.0
* Add Ability to integrate with Github repository by allowing, Clone, Fetch, Pull, commit and push.

### 1.0.16.0
* Fixes Issue with Github native package not being on some computers