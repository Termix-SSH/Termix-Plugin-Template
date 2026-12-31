<div align="center">

<img src="https://termix.site/img/logo.svg" width="120" alt="Termix Logo" />

<h1>Termix Plugin Template</h1>

<p>A starter template for making your own Termix plugin</p>

<p>
  <img src="https://img.shields.io/github/stars/Termix-SSH/Termix-Plugin-Template?style=flat&label=Stars&color=3574f0&labelColor=1a1a1a" />
  <img src="https://img.shields.io/github/forks/Termix-SSH/Termix-Plugin-Template?style=flat&label=Forks&color=3574f0&labelColor=1a1a1a" />
  <a href="https://discord.gg/jVQGdvHDrf"><img alt="Discord" src="https://img.shields.io/discord/1347374268253470720?color=3574f0&labelColor=1a1a1a" /></a>
  <a href="https://donate.termix.site/"><img alt="Donate" src="https://img.shields.io/badge/Donate-Support%20Termix-3574f0?style=flat&labelColor=1a1a1a" /></a>
  <a href="https://scorecard.dev/viewer/?uri=github.com/Termix-SSH/Termix-Plugin-Template"><img alt="OpenSSF Scorecard" src="https://img.shields.io/ossf-scorecard/github.com/Termix-SSH/Termix-Plugin-Template?label=OpenSSF%20Scorecard&style=flat&color=3574f0&labelColor=1a1a1a" /></a>
</p>

</div>

<br />

## Overview

Plugins for [Termix](https://github.com/Termix-SSH/Termix) are made by community members and listed in the [community registry](https://github.com/Termix-SSH/Termix-Registry). This template is a small Hello World plugin you can copy to start your own, and it has one of each thing most plugins need. The full guide is in the [plugin docs](https://docs.termix.site/develop).

<br />

## Features

- A tab you open from the sidebar
- Two API routes behind a permission
- An admin setting
- A table with migrations for SQLite, PostgreSQL and MySQL
- Backend and frontend tests
- A Release workflow that builds your plugin and publishes it as a GitHub release, ready to submit to the registry
- A CI workflow that checks the lockfile and known vulnerabilities, runs the tests, builds and packs the plugin and lints the workflows with zizmor
- An OpenSSF Scorecard workflow that rates your repo's security setup each week. Change the badge link at the top of this README to point at your repo
- A Dependabot config that keeps npm packages and actions up to date

<br />

## Getting Started

You need Node 24 and a Termix server you're an admin on.

1. Click Use this template on GitHub to make your own repo, then clone it.
2. In `manifest.json`, change `id`, `name`, `description`, `author`, `repository` and `docs`. The id is lowercase with dashes, like `my-plugin`. Then search the repo for `hello-world`, `hello_world` and `Hello World` and rename every one to match: the tab, operation and signal ids in `manifest.json`, `package.json`, `authz.json`, `locales/en.json`, `src/`, `tests/`, `docs/index.md` and `CONTRIBUTING.md`.
3. Install the packages, then delete `migrations/` and make it again for your id:

   ```bash
   npm install
   npm run migrations
   npm run format
   ```

4. In Termix, open Settings, then Plugins, and turn on Plugin developer mode under Advanced (before Termix 27.1.0 it is in Settings, General). Then make an API key with Full access under Settings, API keys.
5. Build and install the plugin on your server. It rebuilds and reinstalls every time you save a file:

   ```bash
   npx termix-plugin dev --server http://localhost:30001 --key tmx_your_key
   ```

6. Run the tests and checks before you push:

   ```bash
   npm test
   npm run typecheck
   npm run build
   npm run validate
   ```

7. Write your docs in `docs/`. `docs/index.md` is the page people see first. Settings, permissions, environment variables and the API reference get added for you from `manifest.json` and the `@openapi` comments on your routes.

When you change a table in `src/backend/tables.ts`, run `npm run migrations` to write the migrations again. `npm run pack` makes a `<id>-<version>.tmxplug` file you can install from the Plugins page while developer mode is on.

Using an AI coding tool? It reads `AGENTS.md` (or `CLAUDE.md`), which points it to the full plugin guide that ships with the SDK. Keep the About this plugin section in `AGENTS.md` up to date.

<br />

## Releasing

Work happens on a `dev-X.Y.Z` branch made from `main`, named after the version it'll ship as. `main` only changes when a release merges a dev branch into it.

Run the Release workflow by hand from the dev branch:

- beta publishes `X.Y.Z-beta.N` (N counts up on its own). Only people who turned on beta versions for your plugin get it. Run it as often as you want.
- stable releases `X.Y.Z`, merges the dev branch into `main`, deletes the dev branch and cleans up that version's betas. Add a `## X.Y.Z` section to `CHANGELOG.md` first, it becomes the release notes.
- dry-run builds and packs without publishing anything.

Releases can't be changed once they're out. A release starts as a draft, gets its files and then gets published, and after that its tag and files are locked. So a fix always ships as a new version. Turn on immutable releases in your repo settings (Settings, General, Releases).

No secrets needed. The workflow records GitHub build provenance for the `.tmxplug` so the registry can check where it was built. If a dev branch changes files in `.github/workflows`, add a `TERMIX_PAT` secret (a token with `repo` and `workflow` scopes) so the release can push it to `main`.

<br />

## Submitting

Once a version is released, you can submit it to the [community registry](https://github.com/Termix-SSH/Termix-Registry). The Release run's summary shows the `sha256` to put in your submission. A person reviews every version before it gets listed. See the [submitting guide](https://docs.termix.site/develop/community-registry).

Once it's listed, admins with the community registry turned on can install it from the Plugins page.

To take over one of the old official plugins, fork its repo, keep its id, copy this template's `.github/workflows/release.yml` into the fork and submit it with `"adopts": "<id>"`. People using it then see you as the new maintainer and can switch to your version without losing their data. The registry's [CONTRIBUTING.md](https://github.com/Termix-SSH/Termix-Registry/blob/main/CONTRIBUTING.md) has the steps.

<br />

## Stability

Plugin screens run on a frozen plugin kit that ships inside Termix, so Termix can change its own look without breaking yours. `stable-api.json` in `@termix-ssh/plugin-sdk` lists everything a plugin can rely on. Nothing on it gets removed or changed without at least 6 months notice in that file, with the date and what to use instead. The only exception is a security fix.

Plugins can't replace the app layout or add themes. Termix has one look, in dark and light.

<br />

## Sponsors

For a paid sponsor spot, email [mail@termix.site](mailto:mail@termix.site).

<!-- SPONSORS:START -->

<div align="center">

<br />

<a href="https://www.blacksmith.sh/">
  <img src="https://termix.site/img/sponsors/blacksmith.svg" height="40" alt="Blacksmith" />
</a>
&nbsp;&nbsp;&nbsp;
<a href="https://www.cloudflare.com/">
  <img src="https://termix.site/img/sponsors/cloudflare.png" height="40" alt="Cloudflare" />
</a>
&nbsp;&nbsp;&nbsp;
<a href="https://akamai.com/">
  <img src="https://termix.site/img/sponsors/akamai.svg" height="40" alt="Akamai" />
</a>
&nbsp;&nbsp;&nbsp;
<a href="https://aws.amazon.com/">
  <img src="https://termix.site/img/sponsors/aws.png" height="40" alt="AWS" />
</a>
&nbsp;&nbsp;&nbsp;
<a href="https://rackgenius.com/">
  <img src="https://termix.site/img/sponsors/rackgenius.png" height="40" alt="Rack Genius" />
</a>
&nbsp;&nbsp;&nbsp;
<a href="https://ginernet.com/">
  <img src="https://termix.site/img/sponsors/ginernet.png" height="40" alt="Ginernet" />
</a>
&nbsp;&nbsp;&nbsp;
<a href="https://www.hetzner.com/?mtm_campaign=termix&mtm_medium=referral&mtm_content=sponsoring_link">
  <img src="https://termix.site/img/sponsors/hetzner.png" height="40" alt="Hetzner" />
</a>
&nbsp;&nbsp;&nbsp;
<a href="https://emberswan.com/">
  <img src="https://termix.site/img/sponsors/emberswan.png" height="40" alt="Ember Swan" />
</a>

</div>

<!-- SPONSORS:END -->

<br />

## Support

Report bugs or feature requests for the template in this repo's [issues](https://github.com/Termix-SSH/Termix-Plugin-Template/issues/new/choose). Problems with Termix itself go in the [Termix repo](https://github.com/Termix-SSH/Termix/issues/new/choose).

Questions about making plugins? Join the [Discord](https://discord.gg/jVQGdvHDrf) server.

<br />

## License

Apache License 2.0. See [LICENSE](LICENSE).
