### This document describes public methods of Handsontable 0.9

After Handsontable is constructed, you can modify the grid behavior using the available public methods.

## How to call methods

These are 3 equal ways to call a Handsontable method:

```javascript
//all following examples assume that you constructed Handsontable like this
$('div#example1').handsontable(options);

//now, to use setDataAtCell method, you can either:

//1. get the instance using jQuery wrapper and then call method on the instance (RECOMMENDED)
var ht = $('#example1').handsontable('getInstance');
ht.setDataAtCell(0, 0, 'new value');

//2. OR, call the method using jQuery wrapper (short but hard to read)
$('#example1').handsontable('setDataAtCell', 0, 0, 'new value');

//3. OR, get the instance using $.data and then call method on the instance (obsolete)
var ht = $('#example1').data('handsontable');
ht.setDataAtCell(0, 0, 'new value');
```

## Methods

This is the list of available public methods:

  Option                                                                               | Description
---------------------------------------------------------------------------------------|-------------
 handsontable('updateSettings', options)                                               | Use it if you need to change configuration after initialization
 handsontable('loadData', data)                                                        | Reset all cells in the grid to contain data from the `data` array
 handsontable('render')                                                                | Rerender the table
 handsontable('setDataAtCell',&nbsp;row,&nbsp;col,&nbsp;value,&nbsp;[source])          | Set new value to a cell. To change many cells at once, pass an array of changes in format [[row, col, value], ...] as the only parameter. `col` is the index of **visible** column (note that if columns were reordered, the current order will be used). `source` is a flag for before/afterChange events. If you pass only array of changes then `source` could be set as second parameter.
 handsontable('setDataAtRowProp',&nbsp;row,&nbsp;prop,&nbsp;value,&nbsp;[source])      | Same as above, except instead of `col`, you provide name of the object property (eq. [0, 'first.name', 'Jennifer']).
 handsontable('getDataAtCell', row, col)                                               | Return cell value at `row`, `col`. Col is the index of **visible** column (note that if columns were reordered, the current order will be used)
 handsontable('getDataAtRowProp', row, prop)                                           | Same as above, except instead of `col`, you provide name of the object property (eq. [0, 'first.name'])
 handsontable('countRows')                                                             | Return total number of rows in the grid
 handsontable('countCols')                                                             | Return total number of columns in the grid
 handsontable('rowOffset')                                                             | Return index of first visible row
 handsontable('colOffset')                                                             | Return index of first visible column
 handsontable('countVisibleRows')                                                      | Return number of visible rows
 handsontable('countVisibleCols')                                                      | Return number of visible columns
 handsontable('clear')                                                                 | Empty all cells
 handsontable('clearUndo')                                                             | Clear undo history
 handsontable('getData', [r, c, r2, c2])                                               | Return the current data object (the same that was passed by `data` configuration option or `loadData` method). Optionally you can provide cell range `r`, `c`, `r2`, `c2` to get only a fragment of grid data
 handsontable('alter', 'insert_row', index, amount, [source])                          | Insert new row(s) above the row at given `index`. If index is `null` or `undefined`, the new row will be added after the current last row. Default `amount` equals 1
 handsontable('alter', 'insert_col', index, amount, [source])                          | Insert new column(s) before the column at given `index`. If index is `null` or `undefined`, the new column will be added after the current last column. Default `amount` equals 1
 handsontable('alter',&nbsp;'remove_row',&nbsp;index,&nbsp;amount,&nbsp;[source])      | Remove the row(s) at given `index`. Default `amount` equals 1
 handsontable('alter',&nbsp;'remove_col',&nbsp;index,&nbsp;amount,&nbsp;[source])      | Remove the column(s) at given `index`. Default `amount` equals 1
 handsontable('getCell', row, col)                                                     | Return &lt;td&gt; element for given `row,col`
 handsontable('getCellMeta', row, col)                                                 | Return cell properties for given `row`, `col` coordinates
 handsontable('selectCell',&nbsp;r,&nbsp;c,&nbsp;[r2,&nbsp;c2,&nbsp;scrollToSelection=true]) | Select cell `r,c` or range finishing at `r2,c2`. By default, viewport will be scrolled to selection
 handsontable('deselectCell')                                                          | Deselect current selection
 handsontable('getSelected')                                                           | Return index of the currently selected cells as an array [`startRow`, `startCol`, `endRow`, `endCol`]. Start row and start col are the coordinates of the active cell (where the selection was started).
 handsontable('destroyEditor', [revertOriginal=false])                                 | Destroys current editor, renders and selects current cell. If revertOriginal == false, edited data is saved. Otherwise previous value is restored
 handsontable('getRowHeader', [row])                                                   | Return array of row headers (if they are enabled). If param `row` given, return header at given row as string
 handsontable('getColHeader', [col])                                                   | Return array of col headers (if they are enabled). If param `col` given, return header at given col as string
 handsontable('destroy')                                                               | Remove grid from DOM
 handsontable('isUndoAvailable')                                                       | Return true if undo can be performed, false otherwise
 handsontable('isRedoAvailable')                                                       | Return true if redo can be performed, false otherwise
 handsontable('undo')                                                                  | Undo last edit
 handsontable('redo')                                                                  | Redo edit (used to reverse an undo)
 handsontable('countEmptyRows', [ending])                                              | Returns number of empty rows. If the optional `ending` parameter is true, returns number of empty rows at the bottom of the table
 handsontable('countEmptyCols', [ending])                                              | Returns number of empty columns. If the optional `ending` parameter is true, returns number of empty columns at right hand edge of the table
 handsontable('isEmptyRow', row)                                                       | Return true if the row at the given index is empty, false otherwise
 handsontable('isEmptyCol', col)                                                       | Return true if the column at the given index is empty, false otherwise