Testing in CKEditor 5 is based on [Bender.js](https://github.com/benderjs/benderjs).

These are some of our goals:

 * **Code** merged into the main development branches (e.g. master) **must have tests**.
 * Ideally **80% code coverage**, but if your code have 100% coverage you will receive a cookie :)
 * **Reduce the time spent on manual tests** to the very minimum. This is achieved either by automation or by proper use of Bender’s manual tests feature.

## Libraries used for testing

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

Most of the projects are not able to run tests directly, because they mostly depend on other components and on the CKEditor Framework. Therefore, such projects must be included in a local copy of the `ckeditor5` repository and run as part of the tests available there.

The `ckeditor5` repository has the following structure for tests:

```
ckeditor5/
  src/  -> Main source code.
  tests/  -> Test files.
    _benderjs/  -> Additional Bender.js resources (e.g. plugins).
  bender.js  -> Bender.js configuration file.
  package.json  -> Having a devDependency to Bender.js.
```

This repo will be configured to include tests available in `node_modules/ckeditor5-*/tests/`.