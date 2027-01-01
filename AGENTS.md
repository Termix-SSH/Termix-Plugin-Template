# AGENTS.md

This repo is a [Termix](https://github.com/Termix-SSH/Termix) plugin. These notes are for AI coding tools.

## Read first

Before changing anything, read `node_modules/@termix-ssh/plugin-sdk/PLUGIN-GUIDE.md`. It covers the
manifest, backend, database, frontend, UI, testing, releasing and submitting to the community registry,
and it matches the SDK version installed here. If it is missing, run `npm install`. If it is still missing,
the SDK is older than 1.0.6: run `npm install -D @termix-ssh/plugin-sdk@latest` or read
https://docs.termix.site/develop instead.

`PLUGIN-API.md` next to it lists every `ctx` and `app` call with its type and what it does (SDK 2.14 and newer).

If the guide and the SDK's TypeScript types disagree, the types are right.

## First time setup

If `manifest.json` still has the id `hello-world`, this plugin was just made from the template. Ask the
user for the plugin's id, name and description, then:

1. In `manifest.json`, set `id`, `name`, `description`, `author`, `repository`, `docs`, `category`,
   `icon` and `features`. The id is lowercase with dashes and can't change after the first release.
2. Rename every `hello-world`, `hello_world` and `Hello World` to match: `package.json`,
   `authz.json`, `locales/en.json`, the tab, operation and signal ids in `manifest.json`, the index name in
   `src/backend/tables.ts`, the API paths in `src/backend/routes.ts`, the operation ids in
   `src/backend/operations.ts`, the tab id in `src/frontend/index.tsx`, the tests, `docs/index.md`,
   `CONTRIBUTING.md` and `README.md`. Then run `npm run format`.
3. Delete `migrations/` and run `npm run migrations` so the tables use the new id.
4. Replace the example notes feature with the real one, and fill in "About this plugin" below.

## Commands

```bash
npm run build        # bundle into dist/
npm test             # run the tests
npm run typecheck    # type check
npm run validate     # check manifest.json, migrations, changelog and docs
npm run migrations   # write migrations after changing src/backend/tables.ts
npm run pack         # write <id>-<version>.tmxplug
npm run format       # format with Prettier
```

`npx termix-plugin dev --server <url> --key <tmx_...>` installs the plugin on a Termix server with
developer mode on and reinstalls it on every save. Don't start it unless the user asks.

## The plugin process

The backend runs in its own Node process (plugin API 2). It reaches Termix only through `ctx`, can read only
its own folder and opens no sockets or child processes unless a capability grants it. List every
`ctx.schedule.every` id, `ctx.events.on` topic and `ctx.registry.provide` key in the manifest's `sandbox`
block, await `services.get` and `registry.consume`, and pass only plain data to `ctx`. The tests run with
`createMockCtx({ sandbox: true })`, which applies the same rules. The guide's "The plugin process" section
has the details.

The frontend runs in a sandboxed frame that reaches only its own routes. `tests/frontend/frame.test.ts`
(`checkFrameApp`) and `frame-views.test.ts` (`checkFrameViews`) fail when the plugin registers or reads
something a frame can't. Keep both; the guide's "Frames" section has the rules.

To change a plugin setting for the user, call `app.requestSettingsChange` from a click (Termix 27.1.0 and newer,
check that it exists). Termix asks the user first. To add or remove single items of a list, send `edits` instead of
`values`, and only when `app.settingsChangeFeatures?.listEdits` is true.

## Actions

Declare what the plugin can do in `contributes.operations` and register each handler with `ctx.operations.register` (see `src/backend/operations.ts`). The phone app, the API and plugins that run other plugins' actions then find it on their own. Read the Operations section of PLUGIN-GUIDE.md before adding one.

## What stays stable

Use only what `node_modules/@termix-ssh/plugin-sdk/stable-api.json` lists. Frames run on a frozen plugin kit
inside Termix, and anything not on that list can change without notice. Layouts and themes are not allowed:
Termix refuses plugins that declare `ui:layout`, `ui:theme`, `contributes.layouts` or `contributes.themes`.

## Done means

- `npm test`, `npm run typecheck`, `npm run build`, `npm run validate` and `npm run format:check` pass
  (`validate` checks the built files, so build first)
- `npx termix-plugin migrations --check` passes
- New UI text is in `locales/en.json`, new routes have an `@openapi` block and a test
- New routes and sockets have an entry in `authz.json` (the guide's "Authorization table" section)
- `docs/` and the section below still match what the plugin does
- User facing changes are in `CHANGELOG.md` under the version they ship in

## About this plugin

Keep this section current when the plugin changes: what it does, how it is put together, decisions that
aren't obvious from the code, and anything that has bitten you before.

- What it does: a template example that keeps short notes per user. Replace this.
