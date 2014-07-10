### Changes in current develop branch (to be released as 0.11)

Changes since 0.10.5


Features:

- moved to GitHub organisation: [https://github.com/handsontable/jquery-handsontable](https://github.com/handsontable/jquery-handsontable)
- new feature: <a href="http://handsontable.com/demo/merge_cells.html">merge cells</a> ([#181](https://github.com/warpech/jquery-handsontable/issues/181))
- new feature: <a href="http://handsontable.com/demo/column_resize.html">row resize</a> ([#421](https://github.com/warpech/jquery-handsontable/issues/421))
- native scrollbars is now the only scrollbars mode supported
- option <code>wordWrap</code> (true by default) which changes the CSS 'white-space' property ([#1460](https://github.com/warpech/jquery-handsontable/issues/1460))
- option 'Make read-only/Make writable' option the the context menu ([#1464](https://github.com/warpech/jquery-handsontable/issues/1464))
- Horizontal & vertical alignment [cell renderer]; new method <code>setCellMeta</code>; new hook <code>afterCellMetaReset</code> ([#1465](https://github.com/warpech/jquery-handsontable/issues/1465)) ([demo](http://handsontable.com/demo/align_cell.html))
- HeatMaps ([demo](http://handsontable.com/demo/heatmaps.html))
- <code>manualRowMove</code> plugin ([#556](https://github.com/warpech/jquery-handsontable/issues/556)) ([demo](http://handsontable.com/demo/row_move.html))
- <code>manualRowResize</code> plugin ([#421](https://github.com/warpech/jquery-handsontable/issues/421)) ([demo](http://handsontable.com/demo/row_resize.html))
- <code>autoRowSize</code> row plugin ([#1457](https://github.com/warpech/jquery-handsontable/issues/1457)) ([demo](http://handsontable.com/demo/row_resize.html))
- Set up cell meta in configuration ([#1527](https://github.com/warpech/jquery-handsontable/issues/1527)) ([demo](http://handsontable.com/demo/setup_cell.html))
- Custom borders ([#1461](https://github.com/warpech/jquery-handsontable/issues/1461)) ([demo](http://handsontable.com/demo/custom_borders.html))
- Select entire row and column when clicking on row and column headers ([#1440](https://github.com/warpech/jquery-handsontable/issues/1440))
- Row and column headers context menu ([#265](https://github.com/warpech/jquery-handsontable/issues/265))
- new built-in renderer: <a href="http://handsontable.com/demo/renderers_html.html">htmlRenderer</a>
- new demo: <a href="http://handsontable.com/demo/heatmaps.html">Heatmaps</a> with [Chroma.js](http://driven-by-data.net/about/chromajs/)

Breaking changes:
- `minSpareRows`/`minSpareRows` now only adds new rows/columns (it used also to remove excessive rows and columns) ([#1530](https://github.com/warpech/jquery-handsontable/issues/1530))
- our fast DOM helper is now only accessed in a single way: `Handsontable.Dom`
- Web Components version moved to a separate repo: <a href="https://github.com/handsontable/hot-table">`<hot-table>`</a>


Bug fixing:

- default column headers order doesn't change after modyfing column order ([#1458](https://github.com/warpech/jquery-handsontable/issues/1458))
- number parsing in numeric cell type ([#920](https://github.com/warpech/jquery-handsontable/issues/920))
- much much more small bug fixes