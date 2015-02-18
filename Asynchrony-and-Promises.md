Several editor operations are asynchronous, like the creation of instances and pasting. In an attempt to uniformize (and modernize) the way such operations are handled, we're adopting the [Promises](https://promisesaplus.com/) approach.

## The Promise Class

The entry point for this Promises API is the `Promise` constructor. We are opting to sticking with the [Promise standards defined in ES6](https://people.mozilla.org/~jorendorff/es6-draft.html#sec-promise-objects), which are [widely available in modern browsers](http://caniuse.com/#feat=promises) (except IE).

Full [documentation about this API](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Promise) is available at the MDN.

## Browser Compatibility

As of today, IE is the only to not support the Promises API natively. Therefore the API we will be using will be exposed by our internal `Promise` module.

At a first stage, this module will simply be an alias to the native `Promise` class provided by browsers. This means that CKEditor will not be compatible with IE.

Microsoft already made Promises available natively in the preview versions of IE12 (or whatever name it will have). Therefore we are right now optioning to wait.

If in the future we will feel that older IEs need to be covered, a polyfill for the Promises API will be introduced in our code. Hopefully we'll not have to do this move.