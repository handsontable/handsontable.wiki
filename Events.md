**This page is a proposal for changes in Handsontable. It is a draft that is likely to change in the future**

This page is modelled after http://codemirror.net/doc/manual.html

Events proposals are grouped into Milestones:

 - [Rework callbacks and plugin hooks](https://github.com/warpech/jquery-handsontable/issues?milestone=3&state=open)
 - [Callback for fillHandle](https://github.com/warpech/jquery-handsontable/issues?milestone=4&state=open)
 - [Validation](https://github.com/warpech/jquery-handsontable/issues?milestone=12&state=open)
 - [Callbacks on row/col headers](https://github.com/warpech/jquery-handsontable/issues?milestone=10&state=open)

## Done since 0.8

<dl>
  <dt>onSelection (<code>r: Number</code>, <code>p: Number</code>, <code>r2: Number</code>, <code>p2: Number</code>)</dt>
    <dd>Callback fired while one or more cells are being selected (on mouse move). Parameters:
      <ul>
        <li><code>r</code> selection start row</li>
        <li><code>c</code> selection start column</li>
        <li><code>r2</code> selection end column</li>
        <li><code>c2</code> selection end column</li>
      </ul>
    </dd>

  <dt>onSelectionByProp (<code>r: Number</code>, <code>p: String</code>, <code>r2: Number</code>, <code>p2: String</code>)</dt>
    <dd>The same as above, but data source object property name is used instead of the column number</dd>

  <dt>onSelectionEnd (<code>r: Number</code>, <code>c: Number</code>, <code>r2: Number</code>, <code>c2: Number</code>)</dt>
    <dd>Callback fired after one or more cells are selected (on mouse up). Parameters:
      <ul>
        <li><code>r</code> selection start row</li>
        <li><code>c</code> selection start column</li>
        <li><code>r2</code> selection end column</li>
        <li><code>c2</code> selection end column</li>
      </ul>
    </dd>

  <dt>onSelectionEndByProp (<code>r: Number</code>, <code>p: String</code>, <code>r2: Number</code>, <code>p2: String</code>)</dt>
    <dd>The same as above, but data source object property name is used instead of the column number</dd>

  <dt>onBeforeChange (<code>changes: Array</code>, <code>source: String</code>)</dt>
    <dd><b>Depracated!</b> Now event is called <code>beforeChange</code></dd>

  <dt>onChange (<code>changes: Array</code>, <code>source: String</code>)</dt>
    <dd><b>Depracated!</b> Now event is called <code>afterChange</code>.</dd>

  <dt>onCopyLimit (<code>selectedRowsCount: Number</code>, <code>selectedColsCount: Number</code>, <code>copyRowsLimit: Number</code>, <code>copyColsLimit: Number</code>)</dt>
    <dd>Callback fired if <code>copyRowsLimit</code> or <code>copyColumnsLimit</code> was reached.</dd>
</dl>

## Done in 0.9
<dl>
  <dt>beforeInit ()</dt>
    <dd>Callback fired before Handsontable instance is initiated.<br>
      <b>Note:</b> this can be set only by global PluginHooks instance.
    </dd>

  <dt>beforeRender ()</dt>
    <dd>Callback fired before Handsontable table is rendered.</dd>

  <dt>beforeChange (<code>changes: Array</code>, <code>source: String</code>)</dt>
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

  <dt>beforeGet (<code>var: Object</code>)</dt>
    <dd>Callback fired before getting single value from the data source array.</dd>

  <dt>beforeSet (<code>var: Object</code>)</dt>
    <dd>Callback fired before setting single value from the data source array</dd>

  <dt>beforeGetCellMeta (<code>row: Number</code>, <code>col: Number</code>, <code>cellProperties: Object</code>)</dt>
    <dd>Callback fired before getting cell settings.</dd>

  <dt>afterInit ()</dt>
    <dd>Callback fired after Handsontable instance is initiated.</dd>

  <dt>afterLoadData ()</dt>
    <dd>Callback fired after new data is loaded (by <code>loadData</code> method) into the data source array.</dd>
  <dt>afterRender ()</dt>
    <dd>Callback fired before Handsontable table is rendered.</dd>

  <dt>afterChange (<code>changes: Array</code>, <code>source: String</code>)</dt>
    <dd>Callback fired after one or more cells is changed. Its main use case is to save the input. Parameters:
      <ul>
        <li><code>changes</code> is a 2D array containing information about each of the edited cells <code>[ [row, prop, oldVal, newVal], ... ]</code>. </li>
        <li><code>source</code> is one of the strings: <code>"alter"</code>, <code>"empty"</code>, <code>"edit"</code>, <code>"populateFromArray"</code>, <code>"loadData"</code>, <code>"autofill"</code>, <code>"paste"</code>.</li>
      </ul>
       <b>Note:</b> for performance reasone, the <code>changes</code> array is null for <code>"loadData"</code> source.
    </dd>

  <dt>afterGetCellMeta (<code>row: Number</code>, <code>col: Number</code>, <code>cellProperties: Object</code>)</dt>
    <dd>Callback fired after getting cell settings.</dd>

  <dt>afterGetColHeader (<code>col: Number</code>, <code>TH: DOM Node</code>)</dt>
    <dd>Callback fired after getting info about column header.</dd>

  <dt>afterGetColWidth (<code>col: Number</code>, <code>response: Object</code>)</dt>
   <dd>Callback fired after calculating column width.</dd>

  <dt>afterDestroy ()</dt>
   <dd>Callback fired after destroing Handsontable instance.</dd>

  <dt>afterRemoveRow (<code>index: Number</code>, <code>amount: Number</code>)</dt>
    <dd>Callback is fired when one or more rows are removed. Parameters:
      <ul>
        <li><code>index</code> is an index of starter row.</li>
        <li><code>amount</code> is an anount of removed rows.</li>
      </ul>
    </dd>

  <dt>afterRemoveCol (<code>index: Number</code>, <code>amount: Number</code>)</dt>
    <dd>Callback is fired when one or more columns are removed. Parameters:
      <ul>
        <li><code>index</code> is an index of starter column.</li>
        <li><code>amount</code> is an anount of removed columns.</li>
      </ul>
    </dd>
</dl>

## To be done

<dl>
  <dt>onCreateRow (<code>index: Number</code>, <code>amount: Number</code>)</dt>
    <dd><code>index</code> represents the index of newly created row in the data source array.<br>
  Related tickets: <a href="https://github.com/warpech/jquery-handsontable/pull/122">https://github.com/warpech/jquery-handsontable/pull/122</a></dd>

  <dt>onCreateCol (<code>index: Number</code>, <code>amount: Number</code>)</dt>
    <dd><code>index</code> represents the index of newly created col in the data source array.<br>
  Related tickets: <a href="https://github.com/warpech/jquery-handsontable/pull/122">https://github.com/warpech/jquery-handsontable/pull/122</a></dd>

  <dt>onColumnResize (<code>col: Number</code>, <code>size: Number</code>)</dt>
    <dd>
  Related tickets: <a href="https://github.com/warpech/jquery-handsontable/pull/557">https://github.com/warpech/jquery-handsontable/pull/557</a></dd>

  <dt>onColumnMove (<code>oldIndex: Number</code>, <code>newIndex: Number</code>)</dt>
    <dd>
  Related tickets: <a href="https://github.com/warpech/jquery-handsontable/pull/557">https://github.com/warpech/jquery-handsontable/pull/557</a></dd>

  <dt>onFillCell (<code>index: Number</code>, <code>value: String</code>)</dt>
    <dd>
  Related tickets: <br>
  <a href="https://github.com/warpech/jquery-handsontable/issues/200">https://github.com/warpech/jquery-handsontable/issues/200</a> <br>
  <a href="https://github.com/warpech/jquery-handsontable/issues/133">https://github.com/warpech/jquery-handsontable/issues/133</a> <br>
  <a href="https://github.com/warpech/jquery-handsontable/issues/36">https://github.com/warpech/jquery-handsontable/issues/36</a></dd>

  <dt>onValidate ()</dt>
    <dd>?<br>https://github.com/warpech/jquery-handsontable/issues/451</dd>

  <dt>onRowRender ()</dt>
    <dd>?<br>https://github.com/warpech/jquery-handsontable/issues/346</dd>

  <dt>onColRender ()</dt>
    <dd>?<br>https://github.com/warpech/jquery-handsontable/issues/346</dd>
  
  <dt>onContextMenu ()</dt>
    <dd>?<br>https://github.com/warpech/jquery-handsontable/issues/265</dd>
</dl>
