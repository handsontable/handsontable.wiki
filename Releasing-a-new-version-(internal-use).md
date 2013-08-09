1. Put all changes you consider ready to `develop` branch
2. Start a release (`git flow release start v0.9.13`). Git Flow will checkout the new release branch
3. On release branch:
 - run `grunt test` to make sure tests run in PhantomJS
 - run `grunt sauce` to make sure tests pass in other browsers
 - update files `package.json`, `handsontable.jquery.json`, `bower.json` with next version number 0.9.13
 - run `grunt` to build a version with the new version number inside it
 - verify that `dist/jquery.handsontable.full.js` contains the new version number in second line
 - commit changes `git commit -m "Handsontable 0.9.13"`
3. Finish the release `git flow release finish v0.9.13`. When asked for commit description, write the same as in previous commit ("Handsontable 0.9.13") Changes will be merged back to `master` and `develop` branch
4. Update the website
```
git checkout gh-pages
git merge master
```
5. Push changes
```
git push
git push --tags
```