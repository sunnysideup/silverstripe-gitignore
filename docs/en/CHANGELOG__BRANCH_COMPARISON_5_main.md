# Breaking changes: 5 -> main

Compared: `5` (6373698) -> `main` (e3f4c1c), generated 2026-12-07.

## Summary

The module now requires Silverstripe framework 6.3.10 or newer, so it can no longer be installed on Silverstripe 5 sites.

## Breaking changes

### PHP

- `SunnysideUp\...\AddGitIgnore::GITIGNORE_MARKER` (`src/AddGitIgnore.php`) is now a typed constant (`private const string`). This needs PHP 8.3 or newer. It is private, so only the PHP version requirement matters. Upgrade PHP to 8.3 or newer (unconfirmed: the PHP requirement is not declared in `composer.json`, but typed constants need 8.3).

### Composer

- `silverstripe/framework` constraint raised from `^5.0` to `^6.3.10`. Sites on Silverstripe 5 cannot install this branch. Upgrade the project to Silverstripe 6 first.
- The `require-dev` packages were removed: `sunnysideup/sswebpack_engine_only`, `silverleague/ideannotator`, `phpunit/phpunit`, `squizlabs/php_codesniffer`, `silverstripe/standards` and `phpstan/extension-installer`. This only affects people who develop this module and relied on those tools coming with it. Require them in your own project if you need them.
