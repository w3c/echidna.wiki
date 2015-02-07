# /!\ WORK IN PROGRESS -- DO NOT EDIT /!\

## Table of contents

- [Asynchronous computations](#asynchronous-computations)
- [Immutable data structures](#immutable-data-structures)
- [Side effects](#side-effects)
- [Functional traversal vs. imperative traversal](#functional-traversal-vs-imperative-traversal)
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

## Immutable data structures

- Use collections from [Immutable.js](https://github.com/facebook/immutable-js) ([documentation](http://facebook.github.io/immutable-js/docs/#/) is here).
- Prefer [`Immutable.List`s](http://facebook.github.io/immutable-js/docs/#/List), [`Immutable.Stack`s](http://facebook.github.io/immutable-js/docs/#/Stack), [`Immutable.Set`s](http://facebook.github.io/immutable-js/docs/#/List), ... over mutable `Array`s.
- Prefer [`Immutable.Map`s](http://facebook.github.io/immutable-js/docs/#/Map) over mutable `Object`s.

## Side-effects

- [Side-effects](https://en.wikipedia.org/wiki/Side_effect_(computer_science)) can be a cause of errors that are hard to track down.
- Write pure functions, functions without side-effects.
- Try to respect the following convention: if a function has side effects, it does not return anything.
- Mutating an object is a side effect. Return a modified copy of an element rather than mutating the element itself.

```js
// Good
function addElement(list, element) {
  return list.push(element); // Leaves list unchanged
}

// Bad
function addElement(array, element) {
  array.push(element); // Mutates array
  return array;
}
```

## Functional traversal vs. imperative traversal

- When traversing collections, make your code describe the "What" (you want to do) rather than the "How" (you want to do it). This leads to more meaningful code, focused on the actual behavior you wanted to achieve rather than the mechanics of traversing your collections. Mechanics are now abstracted. Code is also usually shorter and defines less temporary variables.
- As a rule of thumbs, this means less to no uses of `for` and `while` loop, and more uses of `map`, `reduce` and `filter` functions.
- This usually helps to separate concerns.

### Examples

```js
function double(x) { return 2 * x; }

// Good
[1, 2, 3, 4].map(double);

// Bad
function doubleArray(input) {
  var result = [];

  for (var i = 0; i < input.length; ++i) {
    result[i] = double(input[i]); // Only this line matters in the end...
  }

  return result;
}

imperativeDouble([1, 2, 3, 4]);
```

```js
function isEven(x) { return x % 2 === 0; }

// Good
[1, 2, 3, 4].filter(isEven);

// Bad
function evenArray(input) {
  var result = [];

  for (var i in input) {
    if (isEven(i)) result.push(i); // Again, only this line is relevant
  }

  return result;
}

evenArray([1, 2, 3, 4]);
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
