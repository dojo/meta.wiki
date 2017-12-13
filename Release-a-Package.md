*NOTE* This is an internal document for releasing a package as part of the Dojo organisation.

## Checking the release

## Releasing

## Generating release notes

### Using bubba bot

To generate release notes, you need an npm package named [`bubba-bot`](https://www.npmjs.com/package/bubba-bot) installed.

```
$ npm install bubba-bot -g
```

This will add the CLI command `bubba`.  You will also need the GitHub API token for the [`dojo-bot`](https://github.com/dojo-bot) user, so that any API commands you run against GitHub will appear as this bot user.  You will need to ensure that this key is available in the environment under the key `GITHUB_TOKEN`.  For example on MacOS, you would edit your `~/.bash_profile` to export the token:

```
export GITHUB_TOKEN=<<dojo-bot github token>>
```

Once this is done, `bubba` should now function.

All of `bubba`'s commands support the `--help` flag, if you require further assistance outside of this document.

### Listing tags

You can see what tags are available to be released via the `tags` command.  For example if you are interested in `@dojo/core` you would run the following command:

```
$ bubba tags core

bubba – Making Eric's life easier

- Fetching tags for: dojo/core

v0.3.0
v0.2.1 [released]
v0.2.0 [released]
v0.1.0 [released]
```

Each tag will be listed, along with if there is a corresponding GitHub release for that tag.

### Creating release notes

You can create release notes using the `release` command.  For example if you wanted to release `v0.3.0` of `@dojo/core` you would run the following command:

```
$ bubba release core v0.3.0 --prerelease

bubba – Making Eric's life easier

- Creating release notes for: dojo/core v0.3.0

  Processing Commits: [====================] 2/2

> Created release notes for: Release 0.3.0
  at: https://github.com/dojo/core/releases/tag/untagged-<<a hash>>
```

In this case `bubba` will detect the previous release (`v0.2.0`), generate the release notes based on the commits since that point until the `v0.3.0` tag and publish a set of draft release notes, which can be reviewed/edited before publishing.  We also used the `--prerelease` option to indicate to GitHub to mark the release as pre-release.  If we were releasing a non-pre-release version we would omit this option.

### Reviewing and publish the release

When navigating to the URL, you will see something like this:

![Image of draft release notes](./images/Draft-Release-Notes.png)

And if you click _Edit Draft_, you would see markdown like this:

```md
## 👍 Enhancements

* Upgrade to Typescript 2.6.1, turn on strict, and update APIs (#367)

<!-- uncategorized -->
---

* Update intern.json so it can be used with both grunt and intern commands (#369)

```

The bot will have attempted to categorize each commit, based on the labels of the PR or the issue the PR appears to _fix_ or _resolve_.  It will determine _Breaking Changes_ (those marked with the `breaking change` label), _Fixes_ (those marked with the `bug` label), or _Enhancements_ (those marked with the `enhancement` label).  If it can't determine it, it will place at the end in the uncategorized section.  Ideally you would place any uncategorized issues in the appropriate category.

After editing, you can select the _Publish release_ button and now the release will be noted as such on GitHub.

### Using `--from`

In certain situations, the bot might not be able to determine the previous release automatically from a particular tag (if for example the release falls out of alpha-numeric order).  In that case, you can explicitly use the `--from` to generate the release notes.  For example, we could have been explicit with our example above:

```
$ bubba release core v0.3.0 --from v0.2.0
```
