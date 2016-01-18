Status: **Working Draft** ([#5](//github.com/ckeditor/v5-protos/issues/5))

***

[General](#general)<br>
[Whitespace](#whitespace)<br>
[Indentation](#indentation)<br>
[Braces](#braces)<br>
[Multi-line statements and calls](#multi-line-statements-and-calls)<br>
[Strict Mode](#strict-mode)<br>
[Naming](#naming)<br>
[Strings](#strings)<br>
[Enumerables](#enumerables)<br>
[Comments](#comments)<br>
[Privates](#privates)<br>
[Getters](#getters)

***

### General

* **LF for line endings**. Never CRLF.
* Maximum recommended **line length is 120 chars**, but can't be longer than 140 chars.

### Whitespace

* **No trailing spaces**. Empty lines should not contain any spaces.

Whitespace **inside parenthesis** and **before and after operators**:

```javascript
function foo( a, b, c, d, e ) {
	if ( a > b ) {
		c = ( d + e ) * 2;
	}
}

foo( bar() );

( function() {
	// Closure code
} )(); 
```

No whitespace for **empty parenthesis**:

```javascript
var a = function() {
	// Statements
};

a();
```

No whitespace **before colon and semicolon**:

```javascript
var a = 1,
	b = 2;

a( 1, 2, 3 );

for ( var i = 0; i < 100; i++ ) {
	// Statements
}
```

***

### Indentation

* Indentation with **TAB**, for both code and comments. Never use spaces.
* If you want to have the code readable, set **TAB** to **4 spaces** in your IDE.

```javascript
( function() {
	function a() {
		while ( b in a ) {
			if ( b == c ) {
				// Statements
			}
		}
	}
} )();
```

**Multiple variables declaration** indented with 1 tab:

```javascript
var a,
	b = 10,
	c = foo();
```

```javascript
switch ( a ) {
	case 1:
		// Statements
		break;
	case 2:
		// Statements
	default:
		// Statements	
}
```

**Multiple lines condition**. Use **one tab** for each line:

```javascript
if ( some != really.complex &&
	condition || with &&
	( multiple == lines ) )

while ( some != really.complex &&
	condition || with &&
	( multiple == lines ) )
```

***

### Braces

Braces **start at the same line** as the head statement and end aligned with it:

```javascript
function a() {
	// Statements
}

if ( a ) {
	// Statements
} else if ( b ) {
	// Statements
} else {
	// Statements
}

try {
	// Statements
} catch ( e ) {
	// Statements
}
```

***

### Multi-line statements and calls

Whenever there is a multi-line function call:
* put the first param in a new line
* put every param in a separate line indented by one tab
* put the last closing parenthesis in new line, at the same indendation as the call beginning

Examples:
```javascript
var myObj = new MyClass(
	'Some long params',
	'To make this',
	'Multi line'
);

fooBar(
	function() {
		// ... code
	}
);

fooBar(
	new MyClass(
		'Some long params',
		'To make this',
		'Multi line'
	)
);

fooBar(
	'A very long string',
	function() {
		// ... some kind
		// ... of a
		// ... callback
	},
	5,
	new MyClass(
		'It looks well',
		paramA,
		paramB,
		new ShortClass( 2, 3, 5 ),
		'Even when nested'
	)
);
```

***

### Strict Mode

* Strict mode **must be enforced**.

The following must be the **first line in every JavaScript file**, after header comments:

```javascript
'use strict';
```

***

### Naming

The following are lexical rules for naming. Check [Naming Guidelines](./Code-Style-Naming-Guidelines) for further details on conventions.

Variable, functions, namespaces, parameters and all undocumented cases must be named in [lowerCamelCase](http://en.wikipedia.org/wiki/CamelCase):

```javascript
var a,
	myLongNamedVariable = true;

function foo() {
}

function longNamedFunction( example, longNamedParameter ) {
}

CKEDITOR.ui;  // Namespace
CKEDITOR.longNamedNamespace;
```

Classes must be named in [UpperCamelCase](http://en.wikipedia.org/wiki/CamelCase):

```javascript
function MyClass() {
}

var a = new MyClass();
```

Mixins must be named in [UpperCamelCase](http://en.wikipedia.org/wiki/CamelCase), postfixed with "Mixin":

```js
var SomeMixin = new Mixin( {
    method1: ...,
    method2: ...
} );

SomeMixin.mixin( target );
```

Global namespacing variables must be named in [ALLCAPS](http://en.wikipedia.org/wiki/All_caps):

```javascript
// The main entry point of the CKEditor API
var CKEDITOR = {};
```

Constant-like properties must be named in [ALLCAPS](http://en.wikipedia.org/wiki/All_caps) with words separated by underscore:

```javascript
const PI = 3.14
```

Module dependencies parameter naming follows above conventions, depending on the expected type to be returned:

```javascript
CKEDITOR.define( [ 'ckeditor', 'tools', 'mvc/model' ], function( CKEDITOR, tools, Model ) {} );
```

***

### Strings

Use **single quotes**:

```javascript
var a = 'I\'m an example for quotes';
```

Long strings should be **concatenated with plus** (`+`):

```javascript
var html = 'Line 1\n' +
	'Line 2\n' +
	'Line 3';
```
Strings of HTML should use indentation for readability:

```javascript
var html = 
	'<p>' +
		'<span>' + a + '</span>' +
	'</p>';
```

***

### Enumerables

Enumerable constants (i.e. used as flag parameters or returned enums) should be defined as strings and documented using `@typedef`:

```javascript
/**
 * Enum type that specifies relation between two positions.
 * Possible values: `'AFTER'`, `'BEFORE'`, `'SAME'`.
 * @typedef {String} PositionRelation
 */

/**
 * @returns {PositionRelation} Relation between given positions.
 */
function comparePositions( a, b ) {
  // ...
  return 'AFTER';
  // ...
  return 'BEFORE';
  // ...
  return 'SAME';
}

// ...

if ( comparePositions( a, b ) == 'SAME' ) {
 // ...
}
```

***

### Comments

* Comments are always **preceded by a blank line**.
* Comments start with a **capital first letter**, but don't require a period at the end, unless you're writing full sentences.
* There must be a **single space at the start** of the text, right after the comment token.

**Block comments** (`/* ... */`) are used for **documentation only**. Asterisks aligned with space:

```javascript
/**
 * Documentation for the following method.
 *
 * @returns {Object} Something.
 */
someMethod: function() {
	// Statements
}
```

All **other comments** use **line comments** (```//```):

```javascript
// Comment about the following statement.
foo();

// Multiple line comments
// go through several
// line comments as well.
```

**Comments related to tickets/issues**, should not describe the whole issue fully. A short description should be used, together with the ticket number in parenthesis:

```javascript
// Do this otherwise because of an IE bug. (#123)
foo();
```

***

### Privates

Private properties and methods publicly exposed in the API are welcome. This makes it possible to write tests for such parts of the code.

Privates must be **prefixed with underscore** and **documented as `@private`**. For example:

```js
/**
 * Description of the private property.
 *
 * @private
 * @property {Boolean}
 */
this._privateProperty = true;

/**
 * Description of the private method.
 *
 * @private
 */
_myPrivateMethod: function() {
	...
}
```

Privates should be used by local code only and are not guaranteed for backwards compatibility or to even exist on future versions. Therefore cross-code usage is not recommended.

***

### Getters

You can use ES6 getters to simplify class API:

```javascript
class Position {
	// ...
	get offset() {
		return this.path[ this.path.length - 1 ];
	}
}
```

Getter should feel like a natural property. There are several rules you have to follow when creating getters:
* they are fast:
 * avoid using loops,
 * avoid calling methods of this instance unless you are sure that their performance / complexity won't change in the future (i.e. using helper functions is okay),
 * do not call methods of objects of other classes (this is too risky, we won't remember to control their performance / complexity),
* they do not throw,
* they do not change object state,
* they do not return new instances of an object every time (so `foo.bar == foo.bar` is true). It is okay to create a new instance for the first call and cache it if it's possible.