## Microcastle.Button.Base
Button that is styled to look like other microcastle buttons but can do anything

|Name|Type|Description|
|-|-|-|
|text|string|The text to display in the button|
|visible|boolean|Should the button be drawn at all|
|onClick|function|function to executre when clicked|

## Microcastle.Button.Create
Button that opens the editor creating a new entry in a schema

|Name|Type|Description|
|-|-|-|
text	|string	|The text to display in the button
visible	|boolean|	Should the button be drawn at all
schema	|string	|The schema to create a new entry in

## Microcastle.Button.EditAttribute
Button that opens the editor editing an attribute in an entry

|Name|Type|Description|
|-|-|-|
text	|string	|The text to display in the button
visible	|boolean|	Should the button be drawn at all
schema	|string	|The schema of the entry to edit
entry	|string	|The entry to edit
attribute|	string|	The attribute to edit

## Microcastle.Button.EditEntry
Button that opens the editor editing an entry in a schema

|Name|Type|Description|
|-|-|-|
text	|string|	The text to display in the button
visible	|boolean|	Should the button be drawn at all
schema	|string|	The schema of the entry to edit
entry	|string|	The entry to edit


## Microcastle.Button.EditPart
Button that opens the editor editing a part of an attribute in an entry

|Name|Type|Description|
|-|-|-|
text	|string|	The text to display in the button
visible	|boolean|	Should the button be drawn at all
schema	|string|	The schema of the entry to edit
entry	|string|	The entry to edit
attribute	|string|	The attribute to edit
part	|string, number or array|	The part of the attribute to edit


