## Connector

### Connector Function

`Microcastle.MicrocastleConnect(arrayOfSchemasToConnect)(component)`

### Connected Props

`props.microcastle.mcGetAttribute(schemaName, entryID, attributeName)`

Gets the value of attribute

`props.microcastle.mcGetEntry(schemaName, entryID)`

Gets the whole entry

`props.microcastle.mcGetSchema(schemaName)`

Returns immutable js map of {entryName: {attributeName: attributeValue}}

Get all entries in a schema.

## Editor Component

`<Microcastle.MicrocastleEditor schemas={schemas} />`
