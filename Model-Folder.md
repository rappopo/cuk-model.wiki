A model is basically made up of schema, fixture and hooks. All files need to be saved inside the model folder with structure like this:

```
<app dir>
  /cuks
    /model
      /schema
        /contact.json
        /todo.json
        ...
      /fixture
        /contact.json
        ...
      /hook
        /before
          /contact_create.js
          /contact_update.js
          ...
        /after
          todo_create.js
          ...
```

Schema & fixture don't have to be a json file. Since it'll be read with `helper('core:configLoad')`, any supported formats will do.
