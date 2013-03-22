**This page is a proposal for changes in Handsontable. It is a draft that is likely to change in the future**

## Current interface

Constructor:
```js
$('#example').handsontable({
  //options
});
```

Method call (jQuery):
```js
$('#example').handsontable('setDataAtCell', 0, 0, 'New value');
```

Method call (instance):
```js
$('#example').data('handsontable').setDataAtCell(0, 0, 'New value');
```

## Proposed interface

Constructor:
```js
$('#example').handsontable({
  //options
});
```

Method call (jQuery):
```js
$('#example').handsontable('setDataAtCell', 0, 0, 'New value');
```

Method call (instance):
```js
$('#example').handsontable(`getInstance`).setDataAtCell(0, 0, 'New value');
```