# Code Style

## 1. Basics

### 1.1 Whitespace

* **No trailing spaces**. Empty lines should not contain any spaces.
* **LF for line endings**. Never CRLF.

Whitespace **inside parenthesis** and **before and after operators**:

```
function foo( a, b, c, d, e ) {
	if ( a > b ) {
		c = ( d + e ) * 2;
	}
}

foo( bar() );

( function() {
	// closure code
} )(); 

```

No whitespace for **empty parenthesis**:

```
var a = function() {
	// statements
};

a();

```

No whitespace **before colon and semicolon**:

```
var a = 1,
	b = 2;

a( 1, 2, 3 );

for ( var i = 0; i < 100; i++ ) {
	// statements
}

```

### Indentation

* Indentation with **TAB**, for both code and comments. Never use spaces.
* **TAB** is **4 spaces**.

```
( function() {
	function a() {
		while ( b in a ) {
			if ( b == c ) {
				// statements
			}
		}
	}
} )();
```

**Multiple variables declaration** indented with 1 tab:

```
var a,
	b = 10,
	c = foo();
```

**Multiple lines condition**. Use ** one tab** for each line:

```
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
