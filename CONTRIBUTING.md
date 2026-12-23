# Contributing to Hello World

## Development

```bash
npm run build      # build into dist/
npm run test       # run this plugin's tests
npm run typecheck  # type-check this plugin
npm run validate   # check manifest.json
npm run migrations # write migrations after changing src/backend/tables.ts
npm run pack       # pack dist/ into a .tmxplug
npm run format     # format the code with Prettier
```

## Docs

The docs for this plugin are in [docs/](docs/), and `docs` in `manifest.json` links to them. Settings, permissions, services, environment variables and the API reference are made from `manifest.json` and the `@openapi` comments in the code, so keep those up to date instead of writing them by hand. See [writing docs](https://docs.termix.site/develop/docs).

## Releases

Release from a `dev-X.Y.Z` branch with the Release workflow, then submit the version to the [community registry](https://github.com/Termix-SSH/Termix-Registry/blob/main/CONTRIBUTING.md). Never edit or remove a migration that already shipped. Add new ones after it.

## Tests and license

`npm run test` runs locally and on every pull request. Every new feature and bug fix adds or updates a test.

By contributing you agree that your work is licensed under Apache 2.0 and that you have the right to give it, as
[GitHub's terms](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#6-contributions-under-repository-license)
say.
