<hr>
<hr>

<p align=center>⚠⚠ ⚠⚠ ⚠⚠

<p align=center>This wiki <a href="https://github.com/ckeditor/ckeditor5-design/issues/186">served in the early days of CKEditor 5 development</a> and can be <strong>severely outdated</strong>.

<p align=center>Refer to the <a href="http://docs.ckeditor.com/ckeditor5/latest">official CKEditor 5 documentation</a> for up-to-date information.

<hr>
<hr>

<br><br><br>



## ECMAScript 6+ (2015, 2016...)

With CKEditor 5 we are adhering to the most up-to-date web standards in order to design and develop a powerful and modern application. Because of this, in fact, we opted to support modern browsers, exclusively.

JavaScript is evolving and modern browsers are adopting the newest standards. Currently [all browsers support ES5 new features](http://kangax.github.io/compat-table/es5/) and many [ES6 features are supported in all major browsers](https://kangax.github.io/compat-table/es6/).

We'll use ES6+ features that are already natively supported in at least Chrome (our development browser choice), are soon to be implemented in other browsers, and can be easily transpiled or polyfilled to work in other browser (in the build version of CKEditor or while testing in other browsers). It means that we can freely use e.g. classes, maps, sets, `let/const`, symbols and ES6 promises during the development process without the need to transpile these features.

At the same time, we decided to use ES6 modules which are not yet supported by any browser. The CKEditor builder uses [Babel](https://babeljs.io/) to transpile ES6 modules to AMD modules in order to run the code in browser environment. The code can also be transpiled to other module systems, like [CommonJS](http://wiki.commonjs.org/wiki/Modules/1.1), in order to execute it in different environments.

Thanks to choosing the strategy of transpiling the minimal set of ES6 features we don't need sourcemaps and don't hit many inconveniences which they cause. At the same time, we're able to release totally ES5-compatible product by transpiling all ES6 features.