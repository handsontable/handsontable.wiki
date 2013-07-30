## Testing with Sauce Labs

1. Create a Sauce account
2. Save your account credentials in env variables SAUCE_USERNAME and SAUCE_ACCESS_KEY
3. In `Gruntfile.js`, `browsers` is the array of browsers that will be tested. You can adjust the browser definition list to test only the browsers you want (makes it faster).
4. In `Gruntfile.js`, `concurrency` should have the same value as your Sauce account's "Parallel tests" limit (3 for open source projects)
5. Execute `grunt sauce` (or `grunt sauce:handsontable`, `grunt sauce:walkontable`)
6. Log in to your Sauce account to see the results

More info:
https://github.com/axemclion/grunt-saucelabs
https://saucelabs.com/docs/connect