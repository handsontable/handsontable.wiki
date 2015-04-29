# Building your own Handsontable

The build process is done using **[Grunt](http://gruntjs.com/)** tool and bunch of Grunt tasks that are defined in [Gruntfile.js](https://github.com/handsontable/handsontable/blob/master/Gruntfile.js).

During the build process, the source files located in directory `src/*` are transformed into output files:

 - `./dist/handsontable.js`
 - `./dist/handsontable.css`
 - `./dist/handsontable.full.js`
 - `./dist/handsontable.full.css` (more info about dist packages [here](https://github.com/handsontable/handsontable/tree/master/dist))
 - `./dist/handsontable.full.min.js`
 - `./dist/handsontable.full.min.css`

It is advised that you never modify the above files but rather make changes in the `src/` directory and then run a proper build. This is especially important if you want to contribute your changes back to Handsontable using a pull request.

## Grunt tasks

Currently, the following tasks are available for building Handsontable:

 - `grunt` - runs a single build
 - `grunt build` - runs a single build but without code quality checking
 - `grunt jshint` - checks code quality
 - `grunt watch` - watches for changes in source directory and runs a build when a change is observed. For faster rebuild when a change is observed watcher triggers task which builds files without minify.
 - `grunt --force default watch` - runs a single build and then watches for changes
 - `grunt test` - runs a single build followed by Jasmine test suite executed in PhantomJS. Note that there is a known issue when running PhantomJS on Node.js 0.10.0. If you experience this problem, try to downgrade to Node.js 0.8.22, delete "node_modules" directory and call "npm install" again.

You can create your own tasks by editing `Gruntfile.js`

## Running your first build

To run your own build, follow the below steps:

1. Install Node.js (available for Windows, Mac and Linux). This will also install NPM (Node Package Manager) that handles all the dependencies. Handsontable was tested with Node.js 0.8.20
2. Clone Handsontable repository on your local disk and go to the directory where you cloned it
3. Install Grunt CLI as a global NPM module (`npm install -g grunt-cli`). More about that on [Grunt - Getting Started](http://gruntjs.com/getting-started)
4. Run `npm install` to download all the dependencies defined in `package.json`. The dependencies will be downloaded into a new directory `node_modules`, that is ignored by Git
5. Run `grunt` to make your first build!

If it works correctly, you should see something like:

![Grunt output screenshot](http://i.imgur.com/3ahfKUah.png)

## Customizing your own Handsontable package

For more advanced users we prepared a tool called `hot-builder`. By this tool you can customize Handsontable by excluding or including plugins. 

To install hot-builder run `npm install hot-builder -g`. 

To build Handsontable run `hot-builder build --output-dir hot-dist` in your terminal and select all necessary plugins and hit enter.

If it works correctly, you should see something like:

![Select plugins UI](http://i.imgur.com/1wjeC56h.png)
![Select plugins UI](http://i.imgur.com/FZ4MTY1h.png)

More information and documentation about our tool you can find at [https://github.com/handsontable/hot-builder](https://github.com/handsontable/hot-builder)
