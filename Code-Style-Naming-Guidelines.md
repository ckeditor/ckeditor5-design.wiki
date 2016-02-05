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
var attr, doc, el, fn, deps, err, id, args, uid, evt;
```

The following are **the only short versions accepted for property names**:

```javascript
this.lang;
this.config;
this.id;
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