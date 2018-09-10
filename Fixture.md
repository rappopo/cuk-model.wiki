A fixture is a set of documents that will be inserted to a model at app start. But it'll only happen if you provide REBUILD=fixture as command line options.

Example:

```js
[
  {
    "name": "James Bond",
    "address": "MI 6",
    "city": "London"
  }, {
    "name": "Jason Born",
    "address": "Hollywood Boulevard",
    "city": "Los Angeles"
  },
  ...
]
```
