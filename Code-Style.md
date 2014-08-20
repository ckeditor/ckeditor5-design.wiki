## 1. Basics

### 1.1 Whitespace

* **No trailing spaces**. Empty lines should not contain any spaces.
* **LF for line endings**. Never CRLF.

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

### 1.2 Indentation

* Indentation with **TAB**, for both code and comments. Never use spaces.
* **TAB** is **4 spaces**.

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

**Multiple lines condition**. Use **one tab** for each line:

```javascript
if ( some != really.complex &&
	condition || with &&
	( multiple == lines ) )

while ( some != really.complex &&
	condition || with &&
	( multiple == lines ) )
```

### Curly Braces

### Strict Mode

### Variable Naming
