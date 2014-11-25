CKEditor 5 Development Code

## Components

CKEditor 5 is a big project composed by several components, all them spread around dozens of different repositories:

* **ckeditor5-core**: the core API.
* **ckeditor5-plugin-&lt;plugin_name&gt;**: a series of repos, each one dedicated to a plugin.
* **ckeditor5-ui**: the default UI library.

Development on these repos are to be run isolate, theoretically. This means that if one repo needs features from another one (usually plugins from core), a dedicated request must be made for that repo with argumentation that justify such request on the target repo point of view.

## The "ckeditor5" Repository

As the CKEditor 5 source code is split into several repos, the following requirements take place:

* **Development**: a unified development environment, common for all developers interested on working on CKEditor 5 source code. This should include the source code of all main components and development dedicated tools.

* **Build**: an easy way to "glue" all components together and create a "build", for both customization and release purposes.

* **Issues Tracking**: a single point for tracking issues reported over releases, considering that most of the end-developers will not work with the components directly.

To satisfy all above needs, the "ckeditor5" repository is available. It contains the code used by the official CKEditor team and the one that should be used by any developer interested on either collaboration or working on custom features.

### npm

The whole "magic" behind the "ckeditor5" repository is [npm](https://www.npmjs.org/). It is used to load all CKEditor 5 components and maintain them in synch over different development environments. This means that, the first thing to be done after closing the "ckeditor5" repo is running the following:

```bash
npm install
```

## Releases Building

The "ckeditor5" repo offers all necessary tools to build CKEditor 5 releases. It is as easy as running this:

```bash
grunt build
```

A clean release build will be then placed in the "build" directory.