## Testing in browser

To run tests in your browser, go to the following pages:

* [http://localhost/handsontable/test/E2ERunner.html](http://localhost/handsontable/test/E2ERunner.html) - (Handsontable End-to-End test suite)
* [http://localhost/handsontable/test/UnitRunner.html](http://localhost/handsontable/test/UnitRunner.html) - (Handsontable unit test suite)
* [http://localhost/handsontable/src/3rdparty/walkontable/test/SpecRunner.html](http://localhost/handsontable/src/3rdparty/walkontable/test/SpecRunner.html) - (Walkontable test suite)

## Testing using command line

To run tests in your command line first, make sure that you have installed all dependencies by executing `yarn` command (or `npm install` command).

Useful commands:

- `npm test` - runs all test cases (Handsontable and Walkontable)
- `npm test:e2e` - runs only Handsontable End-to-End tests
- `npm test:e2e --testPathPattern=PluginHooks` - runs only tests were the filename matching to "PluginHooks.js" (as regular expression). 
- `npm test:unit` - runs only Handsontable unit tests
- `npm test:unit --testPathPattern=PluginHooks` - runs only tests were the filename matching to "PluginHooks.js" (as regular expression). 
- `npm test:walkontable` - runs only Walkontable tests
