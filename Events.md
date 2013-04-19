**This page is a proposal for changes in Handsontable. It is a draft that is likely to change in the future**

This page is modelled after http://codemirror.net/doc/manual.html

Events proposals are grouped into Milestones:

 - [Rework callbacks and plugin hooks](https://github.com/warpech/jquery-handsontable/issues?milestone=3&state=open)
 - [Callback for fillHandle](https://github.com/warpech/jquery-handsontable/issues?milestone=4&state=open)
 - [Validation](https://github.com/warpech/jquery-handsontable/issues?milestone=12&state=open)
 - [Callbacks on row/col headers](https://github.com/warpech/jquery-handsontable/issues?milestone=10&state=open)

## Done in 0.8

<dl>
  <dt>`onSelection` ()</dt>
  <dd></dd>
  
  <dt>`onSelectionByProp` ()</dt>
  <dd></dd>
  
  <dt>`onSelectionEnd` ()</dt>
  <dd></dd>

  <dt>`onSelectionEndByProp` ()</dt>
  <dd></dd>
  
  <dt>`onBeforeChange` ()</dt>
  <dd>Callback fired before one or more cells is changed. Its main purpose is to validate the input. Parameters: <ul><li>`changes` is a 2D array containing information about each of the edited cells `[ [row, prop, oldVal, newVal], ... ]`. You can disregard a single change by setting `changes[i][3]` to false, or cancel all edit by returning false.</li></ul></dd>
  
  <dt>`onChange` ()</dt>
  <dd></dd>
  
  <dt>`onCopyLimit` ()</dt>
  <dd></dd>
</dl>

## Done in 0.9

##### `beforeInit` ()
##### `beforeRender` ()
##### `beforeGet` ()
##### `beforeSet` ()
##### `beforeGetCellMeta` ()
##### `afterInit` ()
##### `afterLoadData` ()
##### `afterRender` ()
##### `afterGetCellMeta` ()
##### `afterGetColHeader` ()
##### `afterGetColWidth` ()
##### `afterDestroy` ()

##### `onRemoveRow` ()

##### `onRemoveCol` ()

## To be done

##### `onCreateRow` ( _number_ `index` )
`index` represents the index of newly created row in the data source array

Related tickets: https://github.com/warpech/jquery-handsontable/pull/122