**This page is a proposal for changes in Handsontable. It is a draft that is likely to change in the future**

This page is modelled after http://codemirror.net/doc/manual.html

Events proposals are grouped into Milestones:

 - [Rework callbacks and plugin hooks](https://github.com/warpech/jquery-handsontable/issues?milestone=3&state=open)
 - [Callback for fillHandle](https://github.com/warpech/jquery-handsontable/issues?milestone=4&state=open)
 - [Validation](https://github.com/warpech/jquery-handsontable/issues?milestone=12&state=open)
 - [Callbacks on row/col headers](https://github.com/warpech/jquery-handsontable/issues?milestone=10&state=open)

## Done in 0.8

<dl>
  <dt><code>onSelection</code> ()</dt>
  <dd></dd>
  
  <dt><code>onSelectionByProp</code> ()</dt>
  <dd></dd>
  
  <dt><code>onSelectionEnd</code> ()</dt>
  <dd></dd>

  <dt><code>onSelectionEndByProp</code> ()</dt>
  <dd></dd>
  
  <dt><code>onBeforeChange</code> ()</dt>
  <dd>Callback fired before one or more cells is changed. Its main purpose is to validate the input. Parameters: <ul><li><code>changes</code> is a 2D array containing information about each of the edited cells <code>[ [row, prop, oldVal, newVal], ... ]</code>. You can disregard a single change by setting <code>changes[i][3]</code> to false, or cancel all edit by returning false.</li></ul></dd>
  
  <dt><code>onChange</code> ()</dt>
  <dd></dd>
  
  <dt><code>onCopyLimit</code> ()</dt>
  <dd></dd>
</dl>

## Done in 0.9

##### <code>beforeInit</code> ()
##### <code>beforeRender</code> ()
##### <code>beforeGet</code> ()
##### <code>beforeSet</code> ()
##### <code>beforeGetCellMeta</code> ()
##### <code>afterInit</code> ()
##### <code>afterLoadData</code> ()
##### <code>afterRender</code> ()
##### <code>afterGetCellMeta</code> ()
##### <code>afterGetColHeader</code> ()
##### <code>afterGetColWidth</code> ()
##### <code>afterDestroy</code> ()

##### <code>onRemoveRow</code> ()

##### <code>onRemoveCol</code> ()

## To be done

##### <code>onCreateRow</code> ( _number_ <code>index</code> )
<code>index</code> represents the index of newly created row in the data source array

Related tickets: https://github.com/warpech/jquery-handsontable/pull/122