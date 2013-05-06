# Migration guide to 0.9.x

This document was created in order to help people with migration from Handsontable 0.8.x to 0.9.0 and newer.

## Prototypal settings

## New plugin hook architecture

This code is now defunct:

- `this.$container.on("datachange.handsontable", function (event, changes) { /*...*/}))` - use `afterChange` event