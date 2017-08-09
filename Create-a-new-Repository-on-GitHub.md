*NOTE* This is an internal document for setting up a new repository as part of the Dojo organisation.

## Creating the initial repository

In most cases you should be copying the HEAD of master of `dojo/dojo2-package-template`.  This contains the scaffold of what should go in the repo.  Be kind, and if you find an issue with the template, raise an issue or a PR so others can learn from your sage wisdom.

Once you have it cloned, it is best to _reset_ the repo so none of the commit history of the template comes over to the new repo:

```ts
$ cp -r dojo2-package-template my-awesome-package
$ cd my-awesome-package
$ rm -rf .git
$ git init .
$ git add .
```

You should ensure that the new package name is reflected in the following files:

* `/package.json`
* `/README.md`
* `/tests/intern.ts`

Once you have edited the `package.json` you should be able to do an `npm install` which should add the appropriate package tooling.  Then `grunt`, `grunt test` and `grunt dist` should work.

## Adding on GitHub

You need `dojo` organisational admin rights to setup a new repo.

Go to the organisational page, and click the _New_ repository button.  Enter the name on the next page.  Add a description that matches the description used in the `package.json` and `README.md`.  Do not choose to initialise the repository.

You can now push the repository that your created:

```sh
$ git remote add origin git@github.com:dojo/my-awesome-package.git
$ git push -u origin master
```

Refreshing the GitHub page for the repo should provide you with the repo.

Go into the settings tab and adjust the following settings:

* Options -> Features -> Wikis - disable this
* Options -> Features -> Merge Button - disable this
* Collaborators & Teams - add the _Dojo 2 Committers_ team with _Admin_ access
* Webhooks
  * Add `https://webhooks.gitter.im/e/f117a5b2933baacadb84` as `application/json` with Issues, Pull Requests, Push ticked
  * Add `https://hooks.slack.com/services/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` as `application/json` with an appropriate amount of information being sent.

## Setting up CI

## Setting up on CodeCoverage

## Integration with ZenHub

## Publishing to NPM

