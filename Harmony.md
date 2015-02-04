# Should Echidna switch to ECMAScript 6 (Harmony)?


## Pros

- **[Needs checking]** Native support of [Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
- **[Needs checking]** [Fat arrow functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions):

```js
foo.map(function (x) { return x * x; });
// ... becomes ...
foo.map(x => x * x);
```

## Cons

- Need to run `node` with the `--harmony` flag