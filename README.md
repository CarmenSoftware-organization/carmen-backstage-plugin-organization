# carmen-backstage-plugin-organization

Organization plugin for [Carmen Blue Backstage](https://github.com/CarmenSoftware-organization/carmen-backstage).

Works like a WordPress plugin: the Backstage host mounts this repo as a git submodule and
registers `plugin.ts` in `src/plugins/registry.ts`.

## Install in the host

```bash
git submodule add https://github.com/CarmenSoftware-organization/carmen-backstage-plugin-organization.git src/plugins/organization
```

The mount path must be exactly `src/plugins/organization`: the plugin imports core
(`components/`, `hooks/`, `utils/`, `services/`, `shared/`, `i18n`) by relative path from there.

Then add `import plugin from './organization/plugin';` to `INSTALLED_PLUGINS` in `src/plugins/registry.ts`.

## Routes

- `/clusters`
- `/clusters/new`
- `/clusters/:id/edit`
- `/business-units`
- `/business-units/new`
- `/business-units/:id/edit`
- `/customers`
- `/customers/new`
- `/customers/:id/edit`

## Feature flags

`clusters`, `business_units`, `customers` — switch at `/backstage/features` (`active` / `inactive` / `hide`).

## Develop

This repo does not build or test on its own. Work inside the host's submodule folder and run
`bun run typecheck`, `bun run lint` and `bun run test` from the host root. Commit and push here
first, then commit the new submodule pointer in the host.

Rules for plugins: see `src/plugins/README.md` in the host.
