Allow text to be saved and easily accessible to have added to file.

## Create XML to be read by DragAndDrop
For DragAndDrop to read the XML it needs to be formatted in a special way.
The root Element needs to be called DragAndDrop.
Child Elements that are used are Group, Item and Code.
Group elements can have Group, Item and Code elements inside.
Item Elements can only have Code Elements inside
Code Elements can not have any elements inside of it.

example:
`<DragAndDrop>`
	`<Item Name = "Item1">`
	`</Item>`
	`<Group Name = "Group 1">`
		`<Group Name = "Group 2">`
			`<Item Name = "Item 2">`
				`<Code>Test</Code>`
			`</Item>`
			`<Item Name = "Item3">`
				`<Code>Test</Code>`
			`</Item>`
		`</Group>`
	`</Group>`
`</DragAndDrop>`


## How to use in NotepadCode