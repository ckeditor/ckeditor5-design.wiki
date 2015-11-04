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
### General

For variables and parameters, **commonly accepted short versions** for long names are fine:

```javascript
var attrs, doc, el, fn, op, req, deps, err, id, args, uid;
```

The following are **the only short versions accepted for property names**:

```javascript
this.attrs;
this.el;
this.lang;
this.config;
this.deps;
this.id;
```

#### Dictionary

```
op        operation
req       request
deps      dependencies
```