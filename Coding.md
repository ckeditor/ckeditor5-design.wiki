## ECMAScript 5 (ES5)

With CKEditor 5 we are adhering to the most up-to-date web standards in order to design and develop a powerful and modern application. Because of this, in fact, we opted to support modern browsers, exclusively.

JavaScript is evolving and modern browsers are adopting the newest standards. Currently [all browsers support ES5 new features](http://kangax.github.io/compat-table/es5/). Using such features is thus not only allowed but even welcome.

## ECMAScript 6+ (2015, 2016...)

At the moment of writing this some [ES6 features are supported by some browsers](https://kangax.github.io/compat-table/es6/) (e.g. classes) while many are still not available. Transpilers such as [Babel](https://babeljs.io/) could come to a rescue, but we [made a decision](https://github.com/ckeditor/ckeditor5-design/issues/63) to adopt ES6+ at slower pace.

We'll use ES6+ features that are already natively supported in at least Chrome (our development browser choice), are soon to be implemented in other browsers, and can be easily transpiled or polyfilled to work in other browser (in the build version of CKEditor). It means that we can use e.g. classes, maps, sets and ES6 promises during the development process without adopting any transpiler.