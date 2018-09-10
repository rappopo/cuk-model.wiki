Properties:

- `attributes` to hold column definitions
  - `type` - column type. Could be one of this: `string`, `integer`, `float`, `date`, `datetime`, `text`
  - `validator` validates input against many built-in validator
- `indexes` property to describe indexes
- `order` to list available columns in custom order
- `behavior` provide some common actions for dataset:
  - `createdAt` fill column with current timestamp on record insertion automatically. If it `true`, column `created_at` will automatically added in `attributes`. If it a string, then it will be used as column name instead. Optional, default: none
  - `updatedAt` the same as above for record update. Optional, default: none

Example:

```js
{
  "attributes": {
    "name" : {
      "type": "string",
      "validator": {
        "required": true
      }
    },
    "address": "string",
    "city": {
      "type": "string"
    }
  },
  "indexes": ["name", "city"],
  "behavior": {
    "createdAt": true,
    "updatedAt": "last_update"
  }
}
```