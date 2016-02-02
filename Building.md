CKEditor 5 is built out of multiple npm packages from which the [ckeditor5](https://github.com/ckeditor/ckeditor5) repository centralizes the environment. See the [Architecture Overview](./Architecture-Overview) and [Repositories](./Repositories) for more information on these subjects.

There are several building scenarios, depending on how the CKEditor 5 is being developed or integrated into some other project. However, all scenarios share one specific trait – the editor files are scattered around those multiple repositories and hence need to be gathered together in a simple directory structure. This process is called **building**.

The common scenarios are:

* Building CKEditor from source.
* Developing CKEditor packages.
* Integrating CKEditor into another project.

## Building CKEditor from Source

In this scenario the developer:

1. clones the [ckeditor5](https://github.com/ckeditor/ckeditor5) repository,
1. installs CKEditor packages by modifying the `package.json` file or running `npm install ckeditor5-<pkg-name>`.
1. runs `npm install` to install all dependencies.

This means that all CKEditor 5 packages and their dependencies (including other CKEditor 5 packages) will be available in the `ckeditor5/node_modules/` directory.

### Deduping Dependencies

Prior to version 3 npm would create a deep structure where dependency's dependencies are located inside its own directory. E.g. if ckeditor5-link required ckeditor5-attribute-style, we would have `ckeditor5/node_modules/ckeditor5-link/node_modules/ckeditor5-attribute-style`. The process of flattening the tree is called *deduping* and since version 3 npm dedupes packages automatically.

However, if there's a conflict between dependency versions (e.g. ckeditor5-link requires ckeditor5-attribute-style in version 5.1.0 while ckeditor5-basic-style requires ckeditor5-attribute-style in version 6.0.0), then npm cannot dedupe packages, so ckeditor5-link and ckeditor5-basic-style would require their own copies of ckeditor-attribute-style. This situation is usually well handled in Node.js environment, but we want to avoid it in the various browser environments for which CKEditor 5 will be built (AMD, ES6 modules, standalone build, etc.). Therefore, once the builder discovers that some package wasn't deduped, it will throw errors (see https://github.com/ckeditor/ckeditor5/issues/76). 