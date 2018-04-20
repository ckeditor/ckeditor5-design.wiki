<hr>
<hr>

<p align=center>⚠⚠ ⚠⚠ ⚠⚠

<p align=center>This wiki <a href="https://github.com/ckeditor/ckeditor5-design/issues/186">served in the early days of CKEditor 5 development</a> and can be <strong>severely outdated</strong>.

<p align=center>Refer to the <a href="http://docs.ckeditor.com/ckeditor5/latest">official CKEditor 5 documentation</a> for up-to-date information.

<hr>
<hr>

<br><br><br>

Testing in CKEditor 5 is based on [Bender.js](https://github.com/benderjs/benderjs).

These are some of our goals:

 * **Code** merged into the main development branches (e.g. master) **must have tests**.
 * **100% code coverage for the editor** (including branches) and ideally above **80% code coverage for development tasks**. 
 * **Reduce the time spent on manual tests** to the very minimum. This is achieved either by automation or by proper use of Bender’s manual tests feature.

## Libraries Used for Testing

 * [Mocha](http://mochajs.org/) as the test framework.
 * [Chai](http://chaijs.com/), in the [expect()](http://chaijs.com/guide/styles/#expect) flavor, as the assertion library.
 * [Sinon.JS](http://sinonjs.org/) for spying and stubbing.

## Test Directories and Files

When it comes to tests, the following is an example of directories and files that should be present in all projects:

```
ckeditor5-<something>/
  src/  -> Main source code.
  tests/  -> Test files.
```

However, most packages will not be able to run their tests by themselves due to the [building process](./Building) being [centralized](https://github.com/ckeditor/ckeditor5/wiki/Development-Environment) in the [main CKEditor 5 development](https://github.com/ckeditor/ckeditor5) repository. Therefore, testing must be performed by installing a concrete package as a `ckeditor5` dependency (see [Development Workflow](https://github.com/ckeditor/ckeditor5/wiki/Development-Workflow)) and running tests from there.

The `ckeditor5` repository has the following structure for tests:

```
ckeditor5/
  src/  -> Main source code.
  tests/  -> Test files.
  bender.js  -> Bender.js configuration file.
  package.json  -> Having a devDependency to Bender.js.
```

The [building process](./Building) moves all source and test files from the main repo and all installed dependencies to the `dist/` directory. Bender.js then reads all test files from there, what means that after changing any file, the editor must be rebuilt. This can be done automatically by running the builder in the watch mode:

```
gulp build --watch
```