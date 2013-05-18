### This document describes configuration options of Handsontable 0.9

## Table of contents

On this page:
- [Constructor options](Options#constructor-options)
- [Column options](Options#column-options)
- [Cell options](Options#cell-options)
- [How does cascading configuration work](Options#how-does-cascading-configuration-work)

## Constructor options

Constructor options are applied using an object literal passed as a first argument to the Handsontable constructor. Example:

```javascript
$('div#example1').handsontable({
 data: myArray,
 width: 400,
 height: 300
})
```

The table below presents configuration options that are interpreted by `handsontable()` constructor:

  Option                 | Type                           | Default          | Description
-------------------------|--------------------------------|------------------|-------------
 `data`                  | array/object/function          | []               | Initial data source that will be bound to the data grid **by reference** (editing data grid alters the data source. See [Understanding binding as reference](http://handsontable.com/demo/understanding_reference.html))
 `width`                 | number/function                | _undefined_      | Height of the grid. Can be a number or a function that returns a number
 `height`                | number/function                | _undefined_      | Width of the grid. Can be a number or a function that returns a number
 `minRows`               | number                         | 0                | Minimum number of rows. At least that many of rows will be created during initialization
 `minCols`               | number                         | 0                | Minimum number of columns. At least that many of columns will be created during initialization
 `maxRows`               | number                         | _Infinity_       | Maximum number of rows
 `maxCols`               | number                         | _Infinity_       | Maximum number of columns
 `startRows`             | number                         | 5                | Initial number of rows. **Notice:** This option only has effect in Handsontable constructor and only if `data` is not provided
 `startCols`             | number                         | 5                | Initial number of columns. **Notice:** This option only has effect in Handsontable constructor and only if `data` is not provided
 `rowHeaders`            | boolean/array                  | false            | Defines if the row headers (1, 2, 3, ...) should be displayed. You can just set it to `true` or specify custom a array `["First", "Second", "Third", ...]`
 `colHeaders`            | boolean/array                  | false            | Defines if the column headers (A, B, C, ...) should be displayed. You can just set it to `true` or specify custom a array `["First Name", "Last Name", "Address", ...]`
 `colWidths`             | array                          | [50, ..]         | Defines if the column widths in pixels (array of numbers)
 `columns`               | array                          | _undefined_      | Defines the cell properties and data binding for certain columns. **Notice:** Using this option sets a fixed number of columns (options `startCols`, `minCols`, `maxCols` will be ignored). See [demo/datasources.html](http://handsontable.com/demo/datasources.html) for examples
 `cells`                 | function(`row`, `col`, `prop`) | _undefined_      | Defines the cell properties for given `row`, `col`, `prop` coordinates
 `dataSchema`            | object                         | _like first row_ | Defines the structure of a new row when data source is an object. See [demo/datasources.html](http://handsontable.com/demo/datasources.html) for examples
 `minSpareCols`          | number                         | 0                | When set to 1 (or more), Handsontable will add a new column at the end of grid if there are no more empty columns
 `minSpareRows`          | number                         | 0                | When set to 1 (or more), Handsontable will add a new row at the end of grid if there are no more empty rows
 `multiSelect`           | boolean                        | true             | If true, selection of multiple cells using keyboard or mouse is allowed
 `fillHandle`            | boolean/string                 | true             | Defines if the fill handle (drag-down and copy-down) functionality should be enabled. Possible values: `true` (to enable in all directions), `"vertical"` or `"horizontal"` (to enable in one direction), `false` (to disable completely).
 `contextMenu`           | boolean/array                  | false            | Defines if the right-click context menu should be enabled. Context menu allows to create new row or column at any place in the grid. Possible values: `true` (to enable basic options), `false` (to disable completely) or array of available strings: `row_above`, `row_below`, `col_left`, `col_right`, `remove_row`, `remove_col`, `undo`, `redo`, `sep1`, `sep2`, `sep3`.
 `undo`                  | boolean                        | true             | If true, undo/redo functionality is enabled
 `outsideClickDeselects` | boolean                        | true             | If true, mouse click outside the grid will deselect the current selection
 `enterBeginsEditing`    | boolean                        | true             | If true, ENTER begins editing mode (like Google Docs). If false, ENTER moves to next row (like Excel) and adds new row if necessary. TAB adds new column if necessary.
 `enterMoves`            | object/function                | {row: 1, col: 0} | Defines cursor move after Enter is pressed (Shift+Enter uses negative vector). Can be an object or a function that returns an object
 `tabMoves`              | object/function                | {row: 0, col: 1} | Defines cursor move after Tab is pressed (Shift+Tab uses negative vector). Can be an object or a function that returns an object
 `autoWrapRow`           | boolean                        | false            | If true, pressing TAB or right arrow in the last column will move to first column in next row
 `autoWrapCol`           | boolean                        | false            | If true, pressing ENTER or down arrow in the last row will move to first row in next column
 `autoComplete`          | array                          | _undefined_      | Autocomplete definitions. See **Defining autocomplete**
 `copyRowsLimit`         | number                         | 1000             | Maximum number of rows than can be copied to clipboard using CTRL+C
 `copyColsLimit`         | number                         | 1000             | Maximum number of columns than can be copied to clipboard using CTRL+C
 `stretchH`              | string                         | hybrid           | [Column stretching](http://handsontable.com/demo/scroll.html) mode. Possible values: `none, hybrid, last, all`. Hybrid mode works as `none` where there is no horizontal scrollbar, and as `last` when the horizontal scrollbar is present.
 `isEmptyRow`            | function(`r`)                  | _undefined_      | Lets you overwrite the default `isEmptyRow` method
 `isEmptyCol`            | function(`c`)                  | _undefined_      | Lets you overwrite the default `isEmptyCol` method
 `manualColumnResize`    | boolean                        | false            | Turn on [Manual column resize](http://handsontable.com/demo/column_resize.html)
 `manualColumnMove`      | boolean                        | false            | Turn on [Manual column move](http://handsontable.com/demo/column_move.html)
 `columnSorting`         | boolean                        | false            | Turn on [Column sorting](http://handsontable.com/demo/sorting.html)
 `currentRowClassName`   | string                         | _undefined_      | Class name for all visible rows in current selection
 `currentColClassName`   | string                         | _undefined_      | Class name for all visible columns in current selection

## Column options

Column options are applied as `columns` property passed to the Handsontable constructor. Example:

```javascript
$('div#example1').handsontable({
  columns: [
    {
     //column options for the first column
     type: 'numeric',
     format: '0,0.00 $'
    },
    {
     //column options for the second column
     type: 'text',
     readOnly: true
    }
  ]
})
```

The table below presents some, but not all column options. Additional options may exist, depending on the cell renderer/editor:

<dl>
  <dt>type : String (default <code>"text"</code>)
    <dd>Shortcut to define combination of cell renderer and editor for the column. Possible values: text, <a href="http://handsontable.com/demo/numeric.html">numeric</a>, <a href="http://handsontable.com/demo/date.html">date</a>, <a href="http://handsontable.com/demo/checkbox.html">checkbox</a>, <a href="http://handsontable.com/demo/autocomplete.html">autocomplete</a>, <a href="http://handsontable.com/demo/handsontable.html">handsontable</a>.
	</dd>
	
  <dt>renderer : String|Function (default <code>"text"</code>)
    <dd>String or rendering function. 
	<br>String may be one of the following predefined values: autocomplete, checkbox, text, numeric.
	<br>Function will receive the following arguments: <code>function(instance, TD, row, col, prop, value, cellProperties) {}</code>
	<br>You can map your own function to a string like this: <code>Handsontable.cellLookup.renderer.myRenderer = myRenderer</code>
	</dd>
	
  <dt>editor : String|Function (default <code>"text"</code>)
    <dd>String or rendering function. 
	<br>String may be one of the following predefined values: autocomplete, checkbox, text, date, handsontable.
	<br>Function will receive the following arguments: <code>function(instance, td, row, col, prop, value, cellProperties) {}</code>
	<br>You can map your own function to a string like this: <code>Handsontable.cellLookup.renderer.myEditor = myEditor</code>
	</dd>
	
  <dt>readOnly : Boolean (default <code>false</code>)
    <dd>Make cell <a href="http://handsontable.com/demo/readonly.html">read only</a>.</dd>
</dl>
 
## Cell options

Any constructor or column option may be overwritten for a particular cell (row/column combination), using `cells` function property to the Handsontable constructor. Example:

```javascript
$('div#example1').handsontable({
  cells: function (row, col, prop) {
    var cellProperties = {}
    if(row === 0 && col === 0) {
      cellProperties.readOnly = true;
    }
    return cellProperties;
  }
})
```

## How does cascading configuration work

Handsontable 0.9 is using *Cascading Configuration*, which is fast way to provide configuration options for whole table, its columns and particular cells.

Consider the following example:

```js
$('div#example1').handsontable({
  readOnly: true,
  columns: [
    {readOnly: false},
    {}
    {}
  ],
  cells: function (row, col, prop) {
    var cellProperties = {}
    if(row === 0 && col === 0) {
      cellProperties.readOnly = true;
    }
    return cellProperties;
  }
});
```

The above notation will result in all TDs being *read only*, except for first column TDs which will be *editable*, except for the TD in top left corner which will still be *read only*.

### The Cascading Configuration model

##### 1. Constructor

Configuration options that are provided using first-level `handsontable({option: "value"})` and `updateSettings` method.

##### 2. Columns

Configuration options that are provided using second-level object `handsontable({columns: {option: "value"}]})`

##### 3. Cells

Configuration options that are provided using second-level function `handsontable({cells: function: (row, col, prop){ /* ... */}})`

### Architecture performance

The Cascading Configuration model is based on prototypal inheritance. It is much faster and memory efficient compared to the previous model that used jQuery extend. See: http://jsperf.com/extending-settings