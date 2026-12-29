<!-- Every pull request closes at least one issue. One line per issue: -->
Closes #

## What changed

<!-- For several issues, list the changes under each issue number. -->

## How it was tested

- [ ] `composer lint`, `composer phpcs` and `composer phpstan` pass
- [ ] `npm run lint` and `npm run validate:theme-json` pass
- [ ] Theme Check and the `WP_DEBUG` run pass (`bin/presubmit/run.sh`, or CI)
- [ ] Tried in WordPress, front end and Site Editor
- [ ] Security: output escaped (patterns too), input validated and sanitized (`composer security`)

<!--
Will merging this make a release? Only if the theme zip changes, that is, a
file .distignore does not exclude (templates, parts, patterns, theme.json,
style.css, assets, readme.txt...). Docs,
tests, CI and config changes make no release. The version goes up by a patch;
add the label release:minor or release:major for more. Don't edit the version
or the changelog by hand: it lists the titles of the issues this PR closes
(user-facing wording, no trademarks such as "Gutenberg"), each prefixed by the
issue's type label (security, enhancement, bug/fix, maintenance). Label dev-only
issues changelog:skip to hide their line (the merge still releases); label the PR
release:skip to merge without releasing (it ships with the next release).
-->
