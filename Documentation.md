# Conventional commits
Conventional commits are locally enforced by using [commitlint](https://commitlint.js.org/) and a git hook (by using Husky).
They are required for the release-please GitHub action, which automatically creates pull requests for new releases with the updated changelog.

## Setting up in an existing project
1. Run these commands
```shell
npm install --save-dev @commitlint/{cli,config-conventional} husky
echo "module.exports = { extends: ['@commitlint/config-conventional'] };" > commitlint.config.js
npx husky install
npx husky add .husky/commit-msg  'npx --no -- commitlint --edit ${1}'
```
2. Add `husky install` to the npm `prepare` script, so it runs when `npm install` is first run:
```json
  "scripts": {
    "prepare": "husky install"
  }
```
## Types
This is a list with commit types and their example scopes within our packages:
* `build`: changing files that are related to package development and distribution tools (e.g. lando, npm, vite...) and updating external dependencies (e.g. laravel/framework, league/csv...)
* `ci`: changes for Continous integration / GitHub actions (e.g. tests, codecov, fix-code-style...)
* `chore`: all other changes that are irrelevant to downstream (e.g. .gitignore, .editorconfig...)
* `docs`: documentation only changes (e.g. README)
* `feat`: adding a new feature, increases the `MINOR` number on release
* `fix`: fixing a bug, increases the `PATCH` number on release
* `perf`: a code change that improves performance
* `refactor`: a code change that neither fixes a bug nor adds a feature
* `revert`: a commit that reverts changes by a previous commit. Message should include the exact message of the reverted commit, e.g.: `revert: build(npm): add prepare script`.
* `style`: changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc.)
* `test`: Adding missing tests or correcting existing tests

The above is mostly copied from [Angular](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines).
