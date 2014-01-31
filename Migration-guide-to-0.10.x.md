### Cell type must be a string

The value of `type` option can only be a string (use `{renderer: someFunction}` instead of `{type: {renderer: someFunction}}`)

`type` option must now be one of the string values: text, number, date, autocomplete, dropdown, checkbox, handsontable, or a custom value defined by a plugin.

The legacy way of using an object literal for the `type` property is not supported anymore.

This is the solution for `Error: Cell type must be a string`

### Autocomplete syntax

Support for old style `{autoComplete: /*...*/}` syntax (deprecated since 0.7.1) has been removed.

Instead please use syntax described at http://handsontable.com/demo/autocomplete.html

Also, please consider switching to the new cell type "Dropdown": http://handsontable.com/demo/dropdown.html