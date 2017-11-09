## Summary

This page explains how to incorporate a custom build of a Dojo 2 package in your application/package in a way that ensure you can raise a PR and have CI run without having the dependent build published on npm.

For example, we will want to use a custom build of `@dojo/widget-core` with the `@dojo/widgets` package, but this can be extended to any other package that uses `grunt-dojo2`.

## Make sure you don't do anything silly

If you regularly release packages you might want to just make sure you can't accidentally publish a package if you mistype a command:

```sh
$ npm logout
```

## Create the custom build

In our local clone of the `widget-core` package, we will want to create the build:

```
$ git checkout feature-branch
$ grunt release --pre-release-tag=rc --dry-run --skip-checks --initial --force
```

This will generate a gzipped tar file in the `dist` directory of our project.  For example: `dist/dojo-widget-core-2.0.0-rc.1.tgz`.

## Copy the distributable

In our target package (`widgets`) we will want to copy over the dependency:

```
$ cd ../widgets
$ mkdir deps
$ cp ../widget-core/dist/dojo-widget-core-2.0.0-rc.1.tgz deps
```

Then we will want to update our `package.json` to point at the custom build:

```json
{
    "peerDependencies": {
        "@dojo/widget-core": "file:./deps/dojo-widget-core-2.0.0-rc.1.tgz"
    }
}
```

## Installation

To ensure all your dependencies are now up to date, you will want to do a full re-install of the dependencies:

```
$ rm -rf node_modules package-lock.json
$ npm install
```

## Committing

In order to make sure the package is available to others and CI, you should commit it:

```
$ git add .
$ git commit -m "Use custom build of widget-core"
```

You should now have something that you can raise a PR that will utilise the custom build during CI as well as a commit that others can use.  You can also have multiple packages, as long as you follow the same pattern for locating the custom builds in the same relative path in each repository.

Of course we would never want to merge this to master, so removing `/deps` and changing the `package.json` to a published version of the package should be done before merging.
