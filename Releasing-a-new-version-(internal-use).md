> :bulb: Note that Handsontable always uses three-segment version numbers: `0.11.0`, `0.11.1`, `0.12.0`, etc.  
For beta releases, we use `0.11.0-beta1`, `0.11.0-beta2`, etc.

To release a new version of Handsontable:

1) Put all changes you consider ready for release to `develop` branch.

2) Start a release (`git flow release start 0.12.0`). Git Flow will checkout the new release branch.

3) On release branch:
 - run `grunt test` to make sure tests run in PhantomJS
 - run `grunt sauce` to make sure tests pass in other browsers
 - perform the regression [Smoke test scenario](https://github.com/handsontable/handsontable/wiki/Smoke-test-scenario)
 - update files `package.json`, `handsontable.jquery.json`, `bower.json` with next version number 0.12.0. You can also search the files for occurrence of the previous version number and replace it
 - run `grunt` to build a version with the new version number inside it
 - verify that `dist/handsontable.full.js` contains the new version number in second line
 - track the build files `git add .`
 - commit changes `git commit -m "0.12.0"`

4) Finish the release `git flow release finish 0.12.0`. Changes will be automatically merged back to `master` and `develop` branch.

5) On `master` branch, create a tag for the version: `git tag -a "0.12.0" -m "0.12.0"`. This tag will be picked up by Bower and GitHub Releases page automatically.

6) Update the static website files
```
git checkout gh-pages
git merge master
```
7) Push changes
```
git checkout gh-pages
git push
git checkout master
git push
git checkout develop
git push
git push --tags
```

8) Publish new released version into NPM registry

Make sure that you are logged as a valid user by typing:
```
npm whoami
```
If you are logged as `handsoncode` then you can publish package ([how to login](https://docs.npmjs.com/getting-started/publishing-npm-packages)):
```
npm publish
```
It will publish handsontable into `latest` tag with version defined in `package.json`.

9) Go to the homepage http://handsontable.com/ and make sure that the new version is available there

10) Make sure the branches `master`, `develop` and `gh-pages` are all updated with the latest version

11) Update the release notes at https://github.com/handsontable/handsontable/releases

11) Shout about the new release on Twitter: https://twitter.com/handsontable