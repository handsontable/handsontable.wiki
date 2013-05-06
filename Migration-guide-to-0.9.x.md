# Migration guide to 0.9.x

This document was created in order to help people with migration from Handsontable 0.8.x to 0.9.0 and newer.

## Prototypal settings

## New plugin hook architecture

These events are now depracated, but will work until 1.0:

- `onBeforeChange` - use `beforeChange` event
- `onChange` - use `afterChange` event

This jQuery events are now defunct:

- `this.$container.on("datachange.handsontable", function () { /*...*/}))` - use `afterChange` event
- `this.$container.on("selection.handsontable", function () { /*...*/}))` - use `onSelection` callback
- `this.$container.on("selectionbyprop.handsontable", function () { /*...*/}))` - use `onSelectionByProp ` callback
- `this.$container.on("selectionend.handsontable", function () { /*...*/}))` - use `onSelectionEnd` callback
- `this.$container.on("selectionendbyprop.handsontable", function () { /*...*/}))` - use `onSelectionEndByProp` callback

deselect