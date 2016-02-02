Status: **Outdated**. Requires review.

***************************

CKEditor 5 code is based on AMD patterns and best practices.

## API

Although CKEditor is distributed with Almond (see bellow), `define` and `require` functions are not defined in the global namespace. They are instead provided through the `CKEDITOR` namespace. Therefore the CKEditor AMD will not conflict with AMD functions already present in web pages.

The CKEditor API provides two main methods for AMD: `CKEDITOR.define` and `CKEDITOR.require`. These are not custom AMD implementations but simply aliases to `define` and `require` provided by either RequireJS (development) or Almond (build).

### AMD Paths

CKEditor designed code, like its code, plugins, etc., must always use `CKEDITOR.define` and `CKEDITOR.require` for loading CKEditor modules. The following are the paths resolution scheme for the development code:

 * *Root* -> `node_modules/ckeditor-core/src/`<br>
   E.g. `'tools/utils'` points to `node_modules/ckeditor-core/src/tools/utils.js`
 * `plugins!<plugin_name>` -> `node_modules/ckeditor-plugin-<plugin_name>/src/`<br>
   E.g. `'plugins!image'` points to `node_modules/ckeditor-plugin-image/src/image.js`<br>
   E.g. `'plugins!image/something'` points to `node_modules/ckeditor-plugin-image/src/something.js`

## The "ckeditor" Module

The "ckeditor" module is the entry point of the API. It is the equivalent to the `CKEDITOR` global variable, the one and only global exposed by the API.

We may or may not create the `CKEDITOR` global, therefore instead of using it directly inside CKEditor development code, it is recommended to include `'ckeditor'` in the module dependencies list.

The "ckeditor" module is exposed as a standard AMD module so the CKEditor API can be loaded though external AMD libraries used on web pages:

```js
require( [ '<ckeditor_distro_path>/ckeditor' ], function( CKEDITOR ) {
	CKEDITOR.create( 'element_id' );
} );
```
## Plugins and AMD

### Plugins Coding

When coding plugins, the following AMD define pattern must be used:

```js
CKEDITOR.define( 'plugins!<plugin_name>', [ 'plugin' ], function( Plugin ) {
	// Returns an instance of the "Plugin" class.
	return Plugin.extend( {
		// Dependencies on other plugins.
		deps: 'pluginX,pluginY',
		// Initialization function.
		init: function() {
			...
		}
	} );
} );
```

Note that plugin dependencies (e.g. "pluginX" and "pluginY") are not loaded here as AMD dependencies. That's because this would make it impossible to call `init()` in the right dependency order.

In any case, if a plugin exposes methods to be called directly, it is valid to include `plugins!<some_plugin>` in the dependencies list.

### Plugins Loading

When an editor instance is created, the `editor.config.plugins` configuration is read and all plugins defined in it are loaded as "AMD requires" by CKEditor. Once all plugins are loaded, an instance of the plugin class is created for each plugin and their `init()` method is called, taking in consideration their `deps` property so dependencies are called first.

## Development Code: RequireJS

Due to the dynamic nature of our development environment, we adopted [RequireJS](http://requirejs.org/) as our AMD library. This means that module files are downloaded when required.

CKEditor doesn't inject RequireJS in the pages dynamically. Therefore, pages intended to use development code must include RequireJS (available in the dev repo as well: `lib/require.js`).

To bootstrap the development code, the `ckeditor.js` file is include. It is the only file to be included in web pages, at any point **after the RequireJS script**. This file provides the minimum integration API and loads the CKEditor core code using AMD, therefore asynchronously.

## Build Code: Almond

To build CKEditor out of its development code, just execute `grunt build`. The resulting `ckeditor.js` file is created using [r.js](http://requirejs.org/docs/optimization.html), having AMD define and require calls parsed and all dependencies properly included in the file. The following is included:

 * The `ckeditor` module and the whole core API boostraped with it.
 * All plugins defined as `'dependencies'` in `package.json`. Plugins are identified by their name, which must match the `ckeditor-plugin-<plugin_name>` pattern.
 
`r.js` will follow plugins' dependencies, so plugin code can be split over different module files.

The resulting build will still use AMD, therefore the builder includes [Almond](https://github.com/jrburke/almond) in the code, having everything enclosed inside a closure, exposing the `CKEDITOR` namespace global, exclusively.

As the build uses Almond, **no module download is possible with the CKEDITOR AMD API**. Still the whole core and plugins modules are include in `ckeditor.js`, so Almond will be able to find AMD dependencies to them. Additional plugins must be included in the page with `<script>` tags.