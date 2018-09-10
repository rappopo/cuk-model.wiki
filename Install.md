To install this package, invoke this command inside your [Rappopo CUK](https://github.com/rappopo/cuk) app directory:

```
$ npm install --save @rappopo/cuk-model
```

This package comes with [@rappopo/dab-memory](https://github.com/rappopo/dab-memory) by default. That means only memory datastore is supported out of the box. If you want to use SQL based datastore for example, you need to install this:

```
$ npm install --save @rappopo/dab-knex
```

All [@rappopo/dab](https://github.com/rappopo/dab) implementation can be used. You also can mix and match any supported datastore in your app. All you have to do is just install its corresponding DAB package.