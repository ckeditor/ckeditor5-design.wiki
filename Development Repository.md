## Components

CKEditor 5 is a big project composed from several components spread around dozens of different repositories:

* `ckeditor5-core`: the core API.
* `ckeditor5-plugin-<plugin_name>`: a series of repos, each one dedicated to a plugin.
* `ckeditor5-ui`: the default UI library.

Development in these repositories is to be run in isolatation, at least theoretically. This means that if one repository needs features from another one (usually plugins from core), a dedicated request must be made for that repository with a reasoning that justifies such request from the target repository's perspective.

## The `ckeditor5` Repository

As the CKEditor 5 source code is split into several repositories, the following requirements are in place:

* **Development**: A unified development environment, common for all developers interested in working on CKEditor 5 source code. This should include the source code of all main components and development tools.

* **Build**: An easy way to "glue" all components together and create a "build", for both customization and release purposes.

* **Issues Tracking**: A single point for tracking issues reported over releases, considering that most of the end-developers will not work with the components directly.

To satisfy all above needs, the `ckeditor5` repository is available. It contains the code used by the official CKEditor team and the one that should be used by any developer interested in either collaboration or working on custom features.

### `npm`

The whole "magic" behind the `ckeditor5` repository is [`npm`](https://www.npmjs.org/). It is used to load all CKEditor 5 components and maintain them in synch over different development environments. This means that the first thing to be done after cloning the `ckeditor5` repository is running the following:

```bash
npm install
```

## Release Building

The `ckeditor5` repository offers all tools needed to build CKEditor 5 releases. It is as easy as running this:

```bash
grunt build
```

A clean release build will then be placed in the `build` directory.