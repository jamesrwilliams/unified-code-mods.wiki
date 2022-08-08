A modification declaration:

```js
const modification = {
  target: "h1",       // Target Node - eventually support DOM selectors
  type: "attribute",  // attribute | element
  key: "data-target", // Target attribute (not-required for element) type actions
  action: 'update',   // insert | update (replace) | remove - 
  original: 'foo',    // For removed and insert operations
  value: "bar"        // New value (not-required for "remove" actions)
}
```
