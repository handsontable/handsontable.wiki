**This page is a proposal for changes in Handsontable. It is a draft that is likely to change in the future**

This page is modelled after http://codemirror.net/doc/manual.html

Events proposals are grouped into Milestones:

 - [Rework callbacks and plugin hooks](https://github.com/warpech/jquery-handsontable/issues?milestone=3&state=open)
 - [Callback for fillHandle](https://github.com/warpech/jquery-handsontable/issues?milestone=4&state=open)
 - [Validation](https://github.com/warpech/jquery-handsontable/issues?milestone=12&state=open)
 - [Callbacks on row/col headers](https://github.com/warpech/jquery-handsontable/issues?milestone=10&state=open)

## Done in 0.8

<dl>
  <dt>onSelection ()</dt>
  <dd></dd>
  
  <dt>onSelectionByProp ()</dt>
  <dd></dd>
  
  <dt>onSelectionEnd ()</dt>
  <dd></dd>

  <dt>onSelectionEndByProp (<code>r: Number</code>, <code>p: Number</code>, <code>r2: Number</code>, <code>p2: Number</code>)</dt>
  <dd></dd>
  
  <dt>onBeforeChange (<code>changes: Array</code>, <code>source: String</code>)</dt>
  <dd>Callback fired before one or more cells is changed. Its main purpose is to validate the input. Parameters: 
    <ul>
      <li>
        <code>changes</code> is a 2D array containing information about each of the edited cells <code>[ [row, prop, oldVal, newVal], ... ]</code>. You can disregard a single change by setting <code>changes[i][3]</code> to false, or cancel all edit by returning false.
      </li>
      <li>
        <code>source</code> is the name of a source of changes.
      </li>
    </ul>
  </dd>
  
  <dt>onChange ()</dt>
  <dd></dd>
  
  <dt>onCopyLimit ()</dt>
  <dd></dd>
</dl>

## Done in 0.9
<dl>
  <dt>beforeInit ()</dt>
  <dd></dd>
  <dt>beforeRender ()</dt>
  <dd></dd>
  <dt>beforeGet ()</dt>
  <dd></dd>
  <dt>beforeSet ()</dt>
  <dd></dd>
  <dt>beforeGetCellMeta ()</dt>
  <dd></dd>

  <dt>afterInit ()</dt>
  <dd></dd>
  <dt>afterLoadData ()</dt>
  <dd></dd>
  <dt>afterRender ()</dt>
  <dd></dd>
  <dt>afterGetCellMeta ()</dt>
  <dd></dd>
  <dt>afterGetColHeader ()</dt>
  <dd></dd>
  <dt>afterGetColWidth ()</dt>
  <dd></dd>
  <dt>afterDestroy ()</dt>
  <dd></dd>

  <dt>onRemoveRow ()</dt>
  <dd></dd>
  <dt>onRemoveCol ()</dt>
  <dd></dd>
</dl>

## To be done

<dl>
  <dt>onCreateRow (<code>index: Number</code>)</dt>
  <dd><code>index</code> represents the index of newly created row in the data source array.<br>
  Related tickets: <a href="https://github.com/warpech/jquery-handsontable/pull/122">https://github.com/warpech/jquery-handsontable/pull/122</a></dd>
</dl>
