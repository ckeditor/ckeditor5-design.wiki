<hr>
<hr>

<p align=center>⚠⚠ ⚠⚠ ⚠⚠

<p align=center>This wiki <a href="https://github.com/ckeditor/ckeditor5-design/issues/186">served in the early days of CKEditor 5 development</a> and can be <strong>severely outdated</strong>.

<p align=center>Refer to the <a href="http://docs.ckeditor.com/ckeditor5/latest">official CKEditor 5 documentation</a> for up-to-date information.

<hr>
<hr>

<br><br><br>Several editor operations are asynchronous, like the creation of instances and file pasting. In an attempt to uniformize (and modernize) the way such operations are handled, we're adopting the [Promises](http://exploringjs.com/es6/ch_promises.html) approach.

## The Promise API

The promise API has been introduced to JavaScript in [ES2015](http://www.ecma-international.org/ecma-262/6.0/) and it's supported by all modern browsers. Polyfills for older browsers exist as well.

Full [documentation about this API](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Promise) is available at the MDN. We also recommend you read the [Promises for asynchronous programming](http://exploringjs.com/es6/ch_promises.html) chapter from [Dr. Axel Rauschmayer](http://rauschma.de/)'s great book [Exploring ES6: Upgrade to the next version of JavaScript](http://exploringjs.com/).
