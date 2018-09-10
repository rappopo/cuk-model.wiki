Sometimes, built-in models belongs to a package just don't suite you. What if you are in a need to add couple of columns or indexes? What to do to have your function called as additional hooks? What should you do? 

Extending the model is the answer.

To extend a model, simply create your custom schema in `extend` folder. Everything inside this folder will be merged or mixed with its source.

## Schema

Example: Adding `phone` and `alt_email` columns on [User Model](https://docs.rappopo.com/cuk-auth#user-model)

First, Create the schema file:

```
$ mkdir -p cuks/auth/extend/model/schema
$ nano user.json
```

Then, put these lines in it:

```js
{
  "attributes": {
    "phone": { "type": "string" },
    "alt_email": { "type": "string", "validator": { "isEmail": true } }
  }
}
```

And save it. Done!

## Fixture

You can also add fixtures. These will be concatenated with its original ones, if any.

First, of course, you need to create its folder:

```
$ mkdir -p cuks/auth/extend/model/fixture
$ nano user.json
```

And then put these as your fixture:

```js
[{
  "_id": "myuserid",
  "username": "myusername",
  "password": "mysuperdupersecretpasswd",
  "name": "Me & Myself",
  "phone": "1234567890",
  "alt_email": "my@domain.com"
}]
```

Don't forget to save. Can't be easier than that, right?

## Hook

What about model hooks? Can you add custom hook for package's models? Big YES:

```
$ mkdir -p cuks/auth/extend/model/hook/before
$ nano user_create.js
```

Put these lines and save:

```js
module.exports = function (cuk) {
  return new Promise((resolve, reject) => {
    ...
    // these will be executed AFTER model's native before hook (if any) is executed
    ...
    resolve(true)
  })
}
```
