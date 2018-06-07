> :bulb: Note that Handsontable always uses three-segment version numbers: `0.11.0`, `0.11.1`, `0.12.0`, etc.  
For beta releases, we use `0.11.0-beta1`, `0.11.0-beta2`, etc.

To release a new version of Handsontable:

1) Put all changes you consider ready for release to `develop` branch.

2) Start a release (`git flow release start 0.12.0`). Git Flow will checkout the new release branch.

3) On release branch:
 - update files `package.json`, `handsontable.jquery.json` with next version number 0.12.0. You can also search the files for occurrence of the previous version number and replace it
- remove `package-lock.json` and `yarn.json`
 - make sure that you've installed the newest modules' versions. You can do so by updating modules via `npm update` (or even better, remove the `node_modules` directory and run a fresh `npm install`). This will generate the new version of `package-lock.json`
- run `yarn` to generate new `yarn.json`
 - update `HOT_RELEASE_DATE` variable in `hot.config.js` with a release date of this version (in DD/MM/YYYY format)
 - run `npm run build` to build a version with the new version number inside it
 - run `npm test`
 - perform the regression smoke test scenario
 - verify that `dist/handsontable.full.js` contains the new version number in second line
 - track the build files `git add .`
 - commit changes `git commit -m "0.12.0"`

4) Finish the release `git flow release finish 0.12.0`. Changes will be automatically merged back to `master` and `develop` branch.

5) Push changes
```
git checkout master
git push
git checkout develop
git push
git push --tags
```

6) Publish new released version into NPM registry

Make sure that you are logged as a valid user by typing:
```
npm whoami
```
If you are logged as `handsoncode` then you can publish package ([how to login](https://docs.npmjs.com/getting-started/publishing-npm-packages)):
```
npm publish
```
It will publish handsontable into `latest` tag with version defined in `package.json`.

7) Publish the new version to NuGet

<sub>*(On Windows)*</sub>
* Using the [NuGet Package Explorer](https://github.com/NuGetPackageExplorer/NuGetPackageExplorer) application, create a `.nupkg` file containing the following data:

Field | Value
------------ | -------------
Id | Handsontable
Version | [new version number]
Title | Handsontable
Authors | Handsoncode
Owners | Handsoncode
Project Url | https://github.com/handsontable/handsontable
License Url | https://github.com/handsontable/handsontable/blob/master/LICENSE
Description | Handsontable is a data grid component with an Excel-like appearance. Built in JavaScript, it integrates with any data source and comes with features like data validation, sorting, grouping, data binding or column ordering.
Release Notes | https://github.com/handsontable/handsontable/releases
Tags | spreadsheet, data grid, table editor, table, excel, handsontable, handsoncode 

* Add the `.js` and `.css` files so they form the following structure:

![NuGet package file structure](https://i.imgur.com/KChTuPJl.png)

* Log in to https://www.nuget.org/ and upload the package.

8) Go to the homepage http://handsontable.com/ and make sure that the new version is available there

9) Make sure the branches `master` and `develop` are all updated with the latest version

10) Update the release notes at https://github.com/handsontable/handsontable/releases

11) Shout about the new release on Twitter: https://twitter.com/handsontable