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

Subscribing to state changes (callback function):
```js
$('#example').handsontable({
  onSelectionEnd: function(row, col, row2, col2) {
    //function body
  }
});
```

Subscribing to state changes (jQuery event):
```js
$('#example').on('selectionend', function(row, col, row2, col2) {
  //function body
})
```

Subscribing to state changes (plugin hook):
```js
/**
Plugin hooks are currently global! It means that plugin executes for 
each Handsontable on a page, even if it is not used. This means that inside 
the hook function, you need to check if the plugin was turned on
in instance settings.
*/
$('example1').handsontable({
  myPlugin: true
});

$('example2').handsontable({
  myPlugin: false
});

Handsontable.PluginHooks.push('afterInit', function() {
  if(this.getSettings().myPlugin) {
    //function body
  }  
});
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
$('#example').data('handsontable').setDataAtCell(0, 0, 'New value');
```

Subscribing to state changes (callback function):
```js
$('#example').handsontable({
  onSelectionEnd: function(row, col, row2, col2) {
    //function body
  }
});
```

Subscribing to state changes (jQuery event):
```js
$('#example').on('selectionend', function(row, col, row2, col2) {
  //function body
})
```

Subscribing to state changes (plugin hook):
```js
/**
Plugin hooks are currently global! It means that plugin executes for 
each Handsontable on a page, even if it is not used. This means that inside 
the hook function, you need to check if the plugin was turned on
in instance settings.
*/
$('example1').handsontable({
  myPlugin: true
});

$('example2').handsontable({
  myPlugin: false
});

Handsontable.PluginHooks.push('afterInit', function() {
  if(this.getSettings().myPlugin) {
    //function body - will only run in #example1
  }  
});
```