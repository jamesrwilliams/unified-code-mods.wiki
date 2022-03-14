This project uses [unifiedjs]() to process files into a universal syntax tree from [syntax-tree/unist](https://github.com/syntax-tree/unist).
You can find a breakdown of the various nodes via the [unist docs](https://github.com/syntax-tree/unist#node).

```js
{
  type: 'element',
  tagName: 'div',
  properties: { className: [ 'supercalifragilisticexpialidocious' ] },
  children: [],
  data: {
    position: { opening: [Object], closing: null, properties: [Object] }
  },
  position: {
    start: { line: 1, column: 1, offset: 0 },
    end: { line: 1, column: 20, offset: 19 }
  }
}
```