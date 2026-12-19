# Template releases

For the template's maintainers. This page is `template-only`: product repositories never get it. How a product repository takes a release is in [upgrading/README.md](upgrading/README.md).

## Ownership of every path

`template-manifest.yaml` gives every path of the template one ownership: `platform`, `shared`, `product`, `template-only` or `sample`. The first rule whose pattern matches a path wins; `*` matches within one folder, `**` across folders. Its `skills` list names the template's skills and their ownership, and each skill's front matter repeats it (`metadata.owner: template-website`, `metadata.ownership`).

`pnpm test` runs `scripts/check-template-manifest.mjs`, so `ci / ci` fails when:

- a file matches no rule;
- a folder in `.agents/skills/` isn't listed under `skills`, or a listed skill has no `SKILL.md`;
- a skill's front matter doesn't match its ownership, or its path has another ownership;
- a skill has no pointer `.claude/skills/<name>/SKILL.md` with the same front matter and ownership, or a pointer has no skill;
- the template block of `AGENTS.md` doesn't list exactly the `platform` and `shared` skills.

In a product repository there is no manifest, and the check passes at once.

When you add a file, give it a rule first. Choose by who changes it after the repository is created:

- `platform`: the platform team, and the product must take every change as it is;
- `shared`: a starting point the product team may adapt;
- `product`: the product's own from the first day;
- `template-only`: about maintaining the template, or only needed to make a repository from it (the init script and its input).
- `sample`: the template's sample content, which makes it a working site. It is shown in the template, `pnpm init-site` deletes it from every new site, and an update never copies it to a product. Only paths can be `sample`, never skills. Today: `src/content/services/**`. The sample pages and texts that every site needs, such as the about page and the legal text drafts, stay `product`.

The rules of `template-only` and `sample` come first in `template-manifest.yaml`, before the broad rules such as `scripts/**` and `src/**`, because the first matching rule wins. `pnpm init-site` finds what to delete by these classes and has no list of its own.

## The init script

`pnpm init-site` (`scripts/init-site.mjs`, input `site.yaml`, schema `site.schema.json`, templates in `scripts/init/`) turns a new copy of the template into a site: [getting-started.md](getting-started.md#a-new-site) says what it does. A change to the template must keep it working:

- A file the script rewrites (`src/site.config.ts`, `src/content.config.ts`, `src/styles/tokens.css`, `src/i18n/index.ts`, `AGENTS.md`, `lighthouserc.json`, `package.json`, `ports.json`, `docker-compose.yml`, `docs/local-ports.md`, `docs/getting-started.md`) changes shape: change the script and its templates with it.
- A new language pack: add it to the `language` list of `site.schema.json` and to `LANGUAGE_NAMES` in the script.
- A new field of `src/lib/site-settings.ts` that every site needs: add it to `site.schema.json`, `settingsOf` and `scripts/init/sample-site.yaml`.
- A new path that only makes sense in the template, or sample content: give it the class `template-only` or `sample` before the broad rules.

The workflow `template-init.yml` runs the script on a copy with each `scripts/init/sample-site*.yaml` and then `pnpm test` and `pnpm test:a11y`, on every PR and every push to `main`. The sample's `template.version` is only an example. When `site.yaml` changes shape, the generator in `tl-product-ideas` changes with it: say so in the release notes.

## Changing the template

Every change is a PR to `main`, and `ci / ci` must pass. `update-from-template`, `scripts/update-from-template.mjs` (with its tests) and `docs/upgrading/README.md` have the same process in all three templates, apart from `metadata.owner` and the examples of the ownership table: change them in all three together. The `release` skill and `docs/deployment.md` of this template describe Cloudflare Pages and are its own.

How developers deploy and release is written in two places that must agree: `docs/deployment.md` ("Ship a change to dev", "Release to staging", "Promote to production", "Roll back", "When a run fails", "Versions and release notes", "Where the staging version is kept") and the `release` skill, which links to those headings and to the workflows' names. Change them together, and keep the headings the skill links to: changing one is breaking. A product repository gets the change only through a template release and its `update-from-template` PR, the canary first ([Releasing](#releasing)).

## Releasing

The template releases by itself through release-please ([.github/workflows/release-please.yml](../.github/workflows/release-please.yml), `release-please-config.json`, `.release-please-manifest.json`). Nobody tags by hand, and never a `v*` tag.

1. **Title every PR as a Conventional Commit** (`feat: …`, `fix: …`, `feat!: …` for a breaking change). A squash merge uses the title, and release-please reads it. Other titles are ignored, so nothing releases. Under `0.x` a feature and a breaking change are a minor version and a fix is a patch. **Breaking** means removing or renaming a path that products use, changing a `docs/` heading a skill links to, renaming a skill or a command, adding a skill name, or a new required variable or secret of the GitHub Environments.
2. When a change merges to `main`, release-please opens or updates one release PR `chore(main): release template-website X.Y.Z` with the new version and `CHANGELOG.md`. The app `trislab-release-please` opens it, so `ci / ci` runs on it.
3. **Add the upgrade notes to the release PR's branch** (`release-please--branches--main--components--template-website`): `docs/upgrading/template-vX.Y.Z.md` (Breaking, Requires, Changes by ownership, Upgrade steps) and a row in the table below. `update-from-template` reads the notes at the tag, so a release without them makes every update PR ask for an agent.
4. A person merges the release PR. release-please tags the merge commit `template-website/vX.Y.Z` and creates the GitHub Release. The app pushes the tag through the bypass of the tag ruleset `release-tag-creation`; if that is refused, check that the app is a bypass actor.
5. The canary `<repository>` takes the release first with `update-from-template`. The other `active` repositories of this template in `catalog/repos.yaml` follow once its update is merged and deployed.

## Releases

| Version | Breaking | Requires | Notes |
| --- | --- | --- | --- |
| `v0.1.0` | yes (first release) | `app-workflows >= v0.2.0` | [template-v0.1.0.md](upgrading/template-v0.1.0.md) |
| `v0.1.1` | no | nothing new | [template-v0.1.1.md](upgrading/template-v0.1.1.md) |
| `v0.1.2` | no | nothing new | [template-v0.1.2.md](upgrading/template-v0.1.2.md) |
| `v0.2.0` | yes (Container Apps to Cloudflare Pages) | the Pages project and the GitHub Environments `dev`, `staging`, `production` with their variables and secret | [template-v0.2.0.md](upgrading/template-v0.2.0.md) |
| `v0.3.0` | yes (`ROBOTS_INDEX` no longer read, `--azure-*` options of `co2-estimate` removed) | nothing new beyond v0.2.0 | [template-v0.3.0.md](upgrading/template-v0.3.0.md) |
| `v0.4.0` | no | nothing new | [template-v0.4.0.md](upgrading/template-v0.4.0.md) |
| `v0.5.0` | no | nothing new | [template-v0.5.0.md](upgrading/template-v0.5.0.md) |
| `v0.6.0` | yes (the release App's variable and secret for `template-update`; hand upgrade steps) | Node.js 22.23.4 locally, a port block per site, `app-workflows >= v0.6.0` | [template-v0.6.0.md](upgrading/template-v0.6.0.md) |
| `v0.6.1` | no | nothing new | [template-v0.6.1.md](upgrading/template-v0.6.1.md) |
| `v0.6.2` | no | nothing new | [template-v0.6.2.md](upgrading/template-v0.6.2.md) |
