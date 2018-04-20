<hr>
<hr>

<p align=center>⚠⚠ ⚠⚠ ⚠⚠

<p align=center>This wiki <a href="https://github.com/ckeditor/ckeditor5-design/issues/186">served in the early days of CKEditor 5 development</a> and can be <strong>severely outdated</strong>.

<p align=center>Refer to the <a href="http://docs.ckeditor.com/ckeditor5/latest">official CKEditor 5 documentation</a> for up-to-date information.

<hr>
<hr>

<br><br><br>

Other than the [standard naming convention syntax](./Code-Style#naming), there are guidelines that should be followed when choosing names.

### Private Properties and Methods

Private properties and methods are **prefixed with an underscore**:

```javascript
  CKEDITOR._counter;
  something._doInternalTask();
```
  
### Methods and Functions

Methods and functions are **almost always** verbs/actions:

```javascript
// Good
execute();
this.getNextNumber()

// Bad
this.editable();
this.status();
```

The exception for the above are get/set methods that are used very often, where the first parameter is the thing to get/set and the second is the optional value (set with it and get without):

```javascript
this.data( 'name' );  // get
this.data( 'name', 'John' );  // set

this.attr( 'title' );  // get
this.attr( 'title', 'Flying plane' );  // set
```

### Properties and Variables

Properties and variables are **almost always** nouns:

```javascript
var editor;
this.name;
this.editable;
```

**Boolean properties and variables** are **always** prefixed by an auxiliary verb:

```javascript
this.isDirty;
this.hasChildren;
this.canObserve;
this.mustRefresh;
```

**Properties that require computation** **can** use getters/setters and are named as nouns instead of having them as `getXXX()` and `setXXX()` methods when they are programmatically and conceptually simple:

```javascript
// Good
this.status;
editor.setEditable();
editor.editable;  // readonly

// Bad
this.getStatus();
this.setStatus( 1 );
editor.editable = x; // setter
```
### Shortcuts

For variables and parameters, **commonly accepted short versions** for long names are fine:

```javascript
var attr, doc, el, fn, deps, err, id, args, uid, evt, env;
```

The following are **the only short versions accepted for property names**:

```javascript
this.lang;
this.config;
this.id;
this.env;
```

### Acronyms and proper names

Acronyms and, partially, proper names are naturally written in uppercase. This may stand against code style rules described above – especially when there is a need to include acronym or proper name in variable or class name. In such case, one should follow these rules:

* acronyms:
 * all lowercase if at the beginning of the variable name: `let domError`
 * default camel case at the beginning of the class name: `class DomError`
 * default camel case inside variable / class name: `function getDomError()`
* proper names:
 * all lowercase if at the beginning of the variable: `let ckeditorError`
 * original case if at the beginning of the class name: `class CKEditorError`
 * original case inside variable / class name: `function getCKEditorError()`

However, two letter acronyms and proper names (if originally written uppercase) should be uppercase. So e.g. `getUI` (not `getUi`).

### CSS Classes

CSS class naming pattern is based on [BEM](https://en.bem.info/) methodology and code-style. All names are in lowercase with optional dash (`-`) between the words.

Top–level building **blocks** begin with mandatory `ck-` prefix:

```CSS
.ck-dialog
.ck-toolbar
.ck-dropdown-menu
```

**Elements** belonging to the block namespace are delimited by double underscore (`__`):

```CSS
.ck-dialog__header
.ck-toolbar__group
.ck-dropdown-menu__button-collapser
```

**Modifiers** are delimited by a single underscore (`_`). Key-value modifiers
follow `block-or-element_key_value` naming pattern:

```CSS
/* Block modifier */
.ck-dialog_hidden
/* Element modifier */
.ck-toolbar__group_collapsed
/* Block modifier as key_value  */
.ck-dropdown-menu_theme_some-theme
```

In HTML:

```html
<div class="ck-reset_all ck-dialog ck-dialog_theme_lark ck-dialog_visible">
    <div class="ck-dialog__top ck-dialog__top_small">
        <h1 class="ck-dialog__top-title">Title of the dialog</h1>
        ...
    </div>
    ...
</div>
```

### ID attributes

HTML ID attribute naming pattern follows [CSS Classes](#css-classes) naming guidelines. Each ID must begin with `ck-` prefix and consist of dash–separated (`-`) words in lowercase:

```html
<div id="ck">...</div>
<div id="ck-unique-div">...</div>
<div id="ck-a-very-long-unique-identifier">...</div>
```