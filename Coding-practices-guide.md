# /!\ WORK IN PROGRESS -- DO NOT EDIT /!\

## Table contents

- [Asynchronous computations](#asynchronous-computations)
- [`eval` is Evil](#eval-is-evil)
- [Tests](#tests)

## Asynchronous computations

- Prefer Promises over callbacks whenever possible. Promises are the future (see what I did?).
- Promises can be confusing. Read about it:
  - The [Promise object on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
  - [Promises](https://www.promisejs.org/) by Forbes Lindesay
  - [Callbacks are imperative, promises are functional](https://blog.jcoglan.com/2013/03/30/callbacks-are-imperative-promises-are-functional-nodes-biggest-missed-opportunity/), by James Coglan
  - [You're Missing the Point of Promises](https://blog.domenic.me/youre-missing-the-point-of-promises/), by Domenic Denicola
- When dealing with Node-style callbacks, use `Promise.denodeify`.

### Examples

```js
// The new readFile returns a promise rather than expecting a callback
var readFile = Promise.denodeify(require('fs').readFile);
```

## `eval` is Evil

- Do not use `eval`.
- `eval` has aliases:
  - Do not use the `Function` constructor.
  - Do not pass strings to `setTimeout` or `setInterval`.

## Tests

- Always provide tests.
- Try to make your tests self-contained. Not doing so can result in unexpected behavior when running tests locally compared to when they are run on the CI instance.

# /!\ WORK IN PROGRESS -- DO NOT EDIT /!\
