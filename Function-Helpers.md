[Clik this](https://github.com/rappopo/cuk/wiki/Helpers) for more info about CUK Helpers

## Common Helpers

| Helper | DAB Method | Params |
|--------|------------|--------|
| `helper('model:find')(name[, params])` | [find](https://docs.rappopo.com/dab/method/common/find) | `query`, `sort`, `page`, `limit` |
| `helper('model:findOne')(name, id[, params])` | [findOne](https://docs.rappopo.com/dab/method/common/find-one) |
| `helper('model:create')(name, body[, params])` | [create](https://docs.rappopo.com/dab/method/common/create) | `skipHook`, `skipValidation` |
| `helper('model:update')(name, id, body[, params])` | [update](https://docs.rappopo.com/dab/method/common/update) | `fullReplace`, `withSource`, `skipHook`, `skipValidation` |
| `helper('model:remove')(name, id[, params])` | [remove](https://docs.rappopo.com/dab/method/common/remove) | `withSource`, `skipHook` |
| `helper('model:bulkCreate')(name, body[, params])` | [bulkCreate](https://docs.rappopo.com/dab/method/bulk/create) | `withDetail`, `skipHook` |
| `helper('model:bulkUpdate')(name, body[, params])` | [bulkUpdate](https://docs.rappopo.com/dab/method/bulk/update) | `withDetail`, `skipHook` |
| `helper('model:bulkRemove')(name, body[, params])` | [bulkRemove](https://docs.rappopo.com/dab/method/bulk/remove) | `withDetail`, `skipHook` |
| `helper('model:copyFrom')(name, src[, params])` | [copyFrom](https://docs.rappopo.com/dab/method/misc/copy-from) |
| `helper('model:copyTo')(name, dest[, params])` | [copyTo](https://docs.rappopo.com/dab/method/misc/copy-to) |

Notes:
- `name`: model name in `<pkgId>:<name>` format
- `id`: wanted record id
- `body`: document body
- `params`: DAB's options & more, optional. See **params** above!
- `src`: DAB source. If it's a string, then it must be a JSON formatted file source
- `dest`: DAB destination. If it's a string, then it'll be the file used to export DAB dataset into

## Misc. Helpers

### helper('model:getConnector')(name)

### helper('model:getDab')(name)

Returns its corresponding DAB instance

### helper('model:getHook')(name, hook)

### helper('model:getIdColumn')(name)

### helper('model:getSchema')(name)

### helper('model:get')(name)

Proxy helper that provide shortcuts to all model methods. Example:

```js
...
const model = helper('model:get')('auth:user')
model.create(body)
  .then(() => {
    return model.find({ query: { name: 'James Bond' })
  })
  .then(...)
...
```


### helper('model:validateDoc')(name, body[, ignore])


