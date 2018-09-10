Hooks are functions that'll get executed if one of these DAB actions are triggered:

| Action | Related File |
| ------ | ---- |
| beforeValidate | hook/before/contact_validate.js |
| beforeCreate | hook/before/contact_create.js |
| beforeUpdate | hook/before/contact_update.js |
| beforeRemove | hook/before/contact_create.js |
| beforeBulkCreate | hook/before/contact_bulk_create.js |
| beforeBulkUpdate | hook/before/contact_bulk_update.js |
| beforeBulkRemove | hook/before/contact_bulk_remove.js |
| afterValidate | hook/after/contact_validate.js |
| afterCreate | hook/after/contact_create.js |
| afterUpdate | hook/after/contact_update.js |
| afterRemove | hook/after/contact_remove.js |
| afterBulkCreate | hook/after/contact_bulk_create.js |
| afterBulkUpdate | hook/after/contact_bulk_update.js |
| afterBulkRemove | hook/after/contact_bulk_remove.js |

Hook functions should return Promise

Example:

```js
'use strict'

module.exports = function (cuk) {
  return new Promise ((resolve, reject) => {
    ...
    // your code here
    ...
    resolve(true)
  })
}
```