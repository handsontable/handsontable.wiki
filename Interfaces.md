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
  'onSelectionEnd': function(row, col, row2, col2) {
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
$('#example1').handsontable({
  'myPlugin': true
});

$('#example2').handsontable({
  'myPlugin': false
});

Handsontable.PluginHooks.push('afterInit', function() {
  if(this.getSettings().myPlugin) {
    //function body - will only run in #example1
  }  
});
```

## Proposed interface

**Any changes in interface will be made with compatibility layer for users migrating from old versions**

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

Method call (instance - **less hackish way than currently**):
```js
$('#example').handsontable('getInstance').setDataAtCell(0, 0, 'New value');
```

Subscribing to state changes (callback function - **now unified with plugin hooks**):
```js
$('#example').handsontable({
  'afterSelectionEnd': function(row, col, row2, col2) {
    //function body
  }
});

/**
* Possible to also use as an array
*/

$('#example').handsontable({
  'afterSelectionEnd': [function(row, col, row2, col2) {
    //function body
  }]
});

/**
* Possible to manage callbacks using addHook/removeHook helper methods
*/

var ht = $('#example').handsontable('getInstance');
var hook = ht.addHook('afterSelectionEnd', function(row, col, row2, col2) {
  //function body
});
ht.removeHook(hook);
```

Subscribing to state changes (jQuery event - **now unified with plugin hooks. But I would rather really remove it or make it optional for performance reasons**):
```js
$('#example').on('afterSelectionEnd', function(row, col, row2, col2) {
  //function body
})
```

Subscribing to state changes (plugin hook - **now possible to add it globally or per instance**):
```js
/**
Plugin hooks are currently global! It means that plugin executes for 
each Handsontable on a page, even if it is not used. This means that inside 
the hook function, you need to check if the plugin was turned on
in instance settings.
*/
$('#example1').handsontable({
  'myPlugin': true
});

$('#example2').handsontable({
  'myPlugin': false
});

//global hook
Handsontable.PluginHooks.addHook('afterSelectionEnd', function() {
  if(this.getSettings().myPlugin) {
    //function body - will only run in #example1
  }  
});

//local hook
$('#example2').handsontable('getInstance').addHook('afterSelectionEnd', function() {
  //function body - will only run in #example2
});
```