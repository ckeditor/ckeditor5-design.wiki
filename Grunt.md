Status: **Working Draft** ([#2](https://github.com/ckeditor/v5-protos/issues/2))

***

It's quite common to have command line tools and commands to be executed routinely in a JavaScript project. For example "linting" or building. Some projects like CKEditor also have specific tasks, like updating language files or building releases.

All tasks should be centralized into grunt. Other than making the execution of such tasks standardized, it also makes it easier to discover available tasks and learn about them.

For JavaScript projects, we expect to have the following Grunt tasks available:

* **jshint**: linting with [JSHint](http://www.jshint.com/).
* **jscs**: code style checker with [JSCS](https://github.com/mdevils/node-jscs).
* **default**: executes all the above.
* **githook**: installs git hooks, usually executing "default" on pre-commit.

We'll avoid having the JSHint and JSCS configuration files, having instead all configurations inside gruntfile.js, to avoid unnecessary mess in the root directory.