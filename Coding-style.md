We aim to provide a clean and performant code that is bug free, easy to maintain and extend. Handsontable is not quite there yet with many of these goals, but we improve the code quality with every release.

If you want to contribute your code to Handsontable, please follow there guidelines:

- Make sure that your code works in IE7-10 and recent versions of Firefox, Chrome, Safari and Opera. If you cannot test all there browsers, describe what browsers have you tested in.
- Please write with performance as number one priority:
  - always favor native DOM over jQuery
  - check out our wiki page with [JavaScript & DOM performance tips](https://github.com/warpech/jquery-handsontable/wiki/JavaScript-&-DOM-performance-tips)
- A function should not be longer than 30 lines of code. If it is, divide it into smaller parts
- When in problem, refer to Douglas Crockford's [Code Conventions for the JavaScript Programming Language](http://javascript.crockford.com/code.html)