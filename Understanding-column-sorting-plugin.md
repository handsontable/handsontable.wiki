Handsontable column sorting plugin adds the ability to change the order of displayed rows, based on the values of cells in selected column.

### How the sorting works
If you want to sort data in your datasource array, you can simply invoke an `Array.prototype.sort()` function and call `render()` function to refresh the table. You don't need any plugin for this. However, this operations alters the structure of the datasource, and in many cases you want to leave the datasource intact, while displaying its content in a specified order. Here's where column sorting plugin comes in handy.

Column sorting plugin works as a proxy between the datasource and the Handsontable rendering module. It can map indices of displayed rows (called logical indices) to the indices of corresponding rows in datasource (called physical indices) and vice versa. This way you can alter the order of rows which are being presented to user, without changing the datasource internal structure.

This simple mechanism gives you a lot of flexibility, but it also introduces a few pitfalls if the developer is not full aware of the way plugin works.

## How to determine if sorting is enabled


### Triggering sorting programicaly 