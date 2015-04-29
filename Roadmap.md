A brain dump of bugs that need to be fixed and feature requests.

## Improvements

- `Slackify` opt-in rather than opt-out. Based on [#74](https://github.com/Mixd/wp-deploy/issues/74)
- Update `prepare.sh` to be on latest WP branch. In addition, find an automated way to do this. Based on [#76](https://github.com/Mixd/wp-deploy/issues/76)
- NGINX equivalent setup as Apache has with the `.htaccess` file. Based on [#77](https://github.com/Mixd/wp-deploy/issues/77)
- Look into refining [run_locally](https://github.com/Mixd/wp-deploy/blob/master/lib/capistrano/tasks/wp.cap#L84) method. Based on [#78](https://github.com/Mixd/wp-deploy/issues/78)
- Specify `database.yml` details through cli aswell as file. PR: [#34](https://github.com/Mixd/wp-deploy/pull/34)
- Look into what wpcli can offer. Based on [#51](https://github.com/Mixd/wp-deploy/pull/51)
- Add index files to all folders for added security on poorly configured servers. PR: [#32](https://github.com/Mixd/wp-deploy/pull/32)
- Better Documentation


## Bug

- Lock `Slackify` down to version. Based on [#72](https://github.com/Mixd/wp-deploy/issues/72)
- Fix `wp:core:update` to successfully get the highest version rather than latest. Based on [#75](https://github.com/Mixd/wp-deploy/issues/75). Pull Request [#80](https://github.com/Mixd/wp-deploy/pull/80)
- Add SSH port number to `uploads` tasks. PR: [#46](https://github.com/Mixd/wp-deploy/pull/46), [#65](https://github.com/Mixd/wp-deploy/pull/65)