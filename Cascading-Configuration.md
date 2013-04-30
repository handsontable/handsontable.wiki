**This page is a proposal for changes in Handsontable 0.9. It is a draft that is likely to change in the future**

## Proposal of new interface - Cascading Configuration

Handsontable 0.9 is using Cascading Configuration, which is fast way to provide configuration options for whole table, its columns and particular cells.

Consider the following example:

```js
$('#example').handsontable({
  cellClassName: "defaultCell",
  columns: [
    {cellClassName: "firstColumnCell"},
    {}
    {}
  ],
  cells: function (row, col, config) {
    if(row === 0 && col === 0) {
      config.cellClassName = "cornerCell";
    }
  }
});
```

The above notation will result in all TDs having `defaultCell` class name, except for first column TDs which will have `firstColumnCell` class name, except for the TD in top left corner which will have `cornerCell` class name.

### The Cascading Configuration model

##### 1. Constructor

Configuration options that are provided using first-level `handsontable({option: "value"})` and `updateSettings` method.

##### 2. Columns

Configuration options that are provided using second-level object `handsontable({columns: {option: "value"}]})`

##### 3. Cells

Configuration options that are provided using second-level function `handsontable({cells: function: (row, col, config){ /* ... */}})`

### Architecture performance

The Cascading Configuration model is based on prototypal inheritance. It is much faster and memory efficient compared to the previous model that used jQuery extend. See: http://jsperf.com/extending-settings