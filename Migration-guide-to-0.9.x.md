# Migration guide to 0.9.x

This document was created in order to help people with migration from Handsontable 0.8.x to 0.9.0+.

## New event architecture

These events are now depracated, but will work until 1.0:

- `onBeforeChange` - use `beforeChange` event
- `onChange` - use `afterChange` event
- `onSelection` - use `afterSelection` event
- `onSelectionByProp` - use `afterSelectionByProp` event
- `onSelectionEnd` - use `afterSelectionEnd` event
- `onSelectionEndByProp` - use `afterSelectionEndByProp` event
- `onCopyLimit` - use `afterCopyLimit` event

This jQuery events are now defunct:

- `this.$container.on("datachange.handsontable", function () { /*...*/}))` - use `afterChange` event
- `this.$container.on("deselect.handsontable", function () { /*...*/}))` - use `afterDeselect` event
- `this.$container.on("selection.handsontable", function () { /*...*/}))` - use `afterSelection` event
- `this.$container.on("selectionbyprop.handsontable", function () { /*...*/}))` - use `afterSelectionByProp` event
- `this.$container.on("selectionend.handsontable", function () { /*...*/}))` - use `afterSelectionEnd` event
- `this.$container.on("selectionendbyprop.handsontable", function () { /*...*/}))` - use `afterSelectionEndByProp` event