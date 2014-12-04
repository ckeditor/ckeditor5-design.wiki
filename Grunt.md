All CKEditor 5 repositories are based on the [CKEditor Boilerplate](https://github.com/ckeditor/ckeditor-boilerplate) project. This means that the [default Grunt tasks](https://github.com/ckeditor/ckeditor-boilerplate#gruntfilejs) defined there are always available.

It is quite common to have command line tools and commands to be executed routinely in a JavaScript project, for example for "linting" or building. Some projects like CKEditor also have specific tasks, like updating language files or building releases.

All tasks should be centralized in Grunt. Other than making the execution of such tasks standardized, it also makes it easier to discover available tasks and learn about them.
