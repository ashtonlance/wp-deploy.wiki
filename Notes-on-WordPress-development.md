wp-deploy is pretty strict about how you develop with WordPress and git, and this will likely differ to how you already work. This page is dedicated to explaining how and why to work within this framework.

## WordPress core

WordPress core is provided as a git submodule. This is great for a number of reasons:

- Helps keep your codebase more modular – your content is kept separate from your WordPress installation
- Ensures everyone working on the project is using the same WP version
- It's easy to update WordPress under version control

You should never edit any files within the submodule. Your `wp-config.php` is generated automatically during setup (see [getting started](https://github.com/Mixd/wp-deploy/wiki#wiki-getting-started)), so you shouldn't try and create/edit this yourself.

wp-deploy comes with a task to update WordPress core to the latest stable version:

```sh
$ bundle exec cap production wp:core:update
```

That basically change directory to `wordpress/`, looks for the latest tag, and checks it out. If you'd prefer to update manually, or want to switch to a particular version then it's easy to do manually:

```sh
$ cd wordpress
$ git fetch --tags
$ git checkout 3.8.1
```

## WordPress plugins and themes

Plugins and themes should be checked into your repository so that they deploy via Capistrano. Plugins/themes are stored in `content` rather than the `wp-content` directory in a traditional WordPress install.

Plugin updates should always be carried out locally and committed to the repository. If you update a plugin in a remote environment, it will be overwritten on your next deployment.

## WordPress uploads

WordPress uploads should NOT be checked into your repository. These are synced between environments with the `uploads:sync` task (see [syncing uploads](https://github.com/Mixd/wp-deploy/wiki#wiki-syncing-uploads)).