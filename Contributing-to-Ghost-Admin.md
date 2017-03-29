This guide is about day-to-day development of [Ghost-Admin](https://github.com/TryGhost/Ghost-Admin) (our ember.js admin client) that can be found in your local Ghost install at `core/client` after following the normal [Ghost installation instructions](https://github.com/TryGhost/Ghost/wiki/Working-with-Ghost#installation)

### Pre-requisites

For ember.js development we have one primary pre-requisite and that is [ember-cli](https://ember-cli.com/user-guide/), this does however have a few other dependencies that we'll go through here.

If you already have these installed it's worth running these commands again as it will update them to the latest version.

1. `npm install -g ember-cli` - makes the `ember` command available
2. `npm install -g bower` - another dependency manager, makes the `bower` command available

<sub>_**Note:** if you've switched to using `yarn` instead of `npm` replace all instances of `npm install -g` in the commands with `yarn global add`_</sub>

#### Watchman

`ember-cli` will make use of `watchman` if it's available, this dependency isn't strictly necessary but it does speed things up and helps ensure that file changes are picked up reliably.

[Check the ember-cli watchman docs](https://ember-cli.com/user-guide/#watchman) for more info and an installation guide.

### Git setup

We use git submodules to manage Ghost's sub-projects such as Ghost-Admin and Casper. The [`npm run init` command](https://github.com/TryGhost/Ghost/wiki/Working-with-Ghost#installation) that is run as part of the Ghost installation will set this up for you but there are a few of things that make it slightly different to the typical single-project git workflow...

1. Treat `core/client` as if it is a clone of the Ghost-Admin repository, it will (mostly) behave as though it's a separate git repository
1. After the initial Ghost installation you will want to configure your `core/client` repo so that you can make PRs and do all that fun git stuff
    1. Ensure you have forked [Ghost-Admin]() and you know your fork's git location (eg. `git@github.com:<username>/Ghost-Admin.git`)
    1. `cd core/client`
    1. `git remote rename origin upstream`
    1. `git remote set-url upstream git@github.com:TryGhost/Ghost-Admin.git`
    1. `git remote add git@github.com:<username>/Ghost-Admin.git origin`
    1. `git remote --verbose` should now output something like this:

        ```
        origin    git@github.com:<username>/Ghost-Admin.git (fetch)
        origin    git@github.com:<username>/Ghost-Admin.git (push)
        upstream  git@github.com:TryGhost/Ghost-Admin.git (fetch)
        upstream  git@github.com:TryGhost/Ghost-Admin.git (push)
        ```
1. You can now use any git command inside `core/client` as normal. Pushes to `origin` will go to your fork from where you can open PRs
1. Run `git checkout master && git pull upstream master` to switch to the `master` branch and update it
1. If you ever need to edit the git config for `core/client` it's _not_ where you might expect at `ghost/core/client/.git/config` but instead located higher up in the directory tree at `ghost/.git/modules/core/client/config`

## Day-to-day development

### Getting up to date with master

Most of the time when you're getting started with development for the day you'll want to ensure that you're working on top of the latest client code. The typical workflow for this is to switch to the `master` branch and pull in changes before making sure you have the latest dependencies installed...

1. `git checkout master`
1. `git pull upstream master`
1. `yarn install`
1. `bower install`

If you were working on a feature branch you'll probably want to rebase it now so that you're working on top of the latest code rather than staying at the point in time you originally created your branch:

1. `git checkout <feature-branch>`
1. `git rebase master`

#### yarn.lock conflicts

When rebasing a feature branch it's possible you'll get conflicts on `yarn.lock` because there were dependency changes in both `master` and `<feature-branch>`. I find the best way to resolve these is to work through the following:

1. Note what dependencies have changed in `package.json` (for this example say dev dep `dev-1` was added and dev dep `dev-2` was removed)
1. `git reset HEAD package.json yarn.lock` - unstage the files
1. `git checkout -- package.json yarn.lock` - remove local changes
1. `yarn add dev-1 -D` - re-adds the dependency and updates yarn.lock
1. `yarn remove dev-2` - removes the dependency and updates yarn.lock
1. `git add package.json yarn.lock` - re-stage the changes
1. `git rebase --continue` - continue with the rebase

That ensures that we're not introducing weird edge cases because we let `yarn` auto-generate the lockfile rather than trying to manually merge potentially incompatible changes.

### Running Ghost and making client changes

### Reviewing PRs

### Managing dependencies

We have a `yarn.lock` file in the repository that is used on Travis for CI tests and by core team members. As such if you are adding/removing/changing dependencies you *always* need to use the corresponding `yarn` commands to ensure that the lockfile is updated and Travis/team mates will have the correct dependencies installed.

- Adding dependencies: `yarn add some-package -D` (all Ghost-Admin deps will be `devDependencies`)
- Removing dependencies: `yarn remove some-package`
  - Note that removing the package from `package.json` manually then running `yarn install` will *not* fully remove the dependency from `yarn.lock`
- Updating dependencies: `yarn add some-package -D --exact`


## Testing

### Tests overview

### Useful commands