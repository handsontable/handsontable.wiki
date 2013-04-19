**This page is a proposal for changes in Handsontable. It is a draft that is likely to change in the future**

This page is modelled after http://codemirror.net/doc/manual.html

Events proposals are grouped into Milestones:

 - [Rework callbacks and plugin hooks](https://github.com/warpech/jquery-handsontable/issues?milestone=3&state=open)
 - [Callback for fillHandle](https://github.com/warpech/jquery-handsontable/issues?milestone=4&state=open)
 - [Validation](https://github.com/warpech/jquery-handsontable/issues?milestone=12&state=open)
 - [Callbacks on row/col headers](https://github.com/warpech/jquery-handsontable/issues?milestone=10&state=open)

## Done in 0.8


### `onSelection` ()
### `onSelectionByProp` ()
### `onSelectionEnd` ()
### `onSelectionEndByProp` ()
### `onBeforeChange` ()
### `onChange` ()
### `onCopyLimit` ()

## Done in 0.9

### `beforeInit` ()
### `beforeRender` ()
### `beforeGet` ()
### `beforeSet` ()
### `beforeGetCellMeta` ()
### `afterInit` ()
### `afterLoadData` ()
### `afterRender` ()
### `afterGetCellMeta` ()
### `afterGetColHeader` ()
### `afterGetColWidth` ()
### `afterDestroy` ()

### `onRemoveRow` ()

### `onRemoveCol` ()

## To be done

### `"onCreateRow"` (<span></span>_number_ `index`)

`index` represents the index of newly created row in the data source array

Related tickets: https://github.com/warpech/jquery-handsontable/pull/122