# Migration guide to 0.8.x

This document was created in order to help people with migration from earlier versions to Handsontable 0.8.0 and newer.

## Virtual rendering

First, you need to know that Handsontable only renders the visible part of the table (referred as **virtual rendering**).

After data change or scrolling the table, every `<TD>` element in the table is cleared from its content and style. Then the `<TD>` is rerendered using a cell renderer function. 

More about cell renderers here: http://handsontable.com/demo/renderers.html

**Note**: if you apply style directly to `<TD>` elements using DOM, this style will be removed when table is rerendered. As a solution, manipulate `<TD>` style only using cell renderer function or use CSS,

## Migration issues

This document answers migration issues reported in the Issues board:

* [#419](https://github.com/warpech/jquery-handsontable/issues/419) - Styling does not reset