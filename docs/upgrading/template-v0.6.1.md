# template-website v0.6.1

The template's repository is now `tl-product-website` (it was `tl-template-website`), so the starters follow one naming. The update script, the skills and the docs use the new name; GitHub redirects the old one. Nothing a site has to do by hand.

## Breaking

No. The release tags stay `template-website/vX.Y.Z`; the old repository name redirects to the new one.

## Requires

Nothing new.

## Changes by ownership

### platform

- **`scripts/update-from-template.mjs`** and its tests (#43): the template `template-website` is fetched from `tl-product-website`. The canary site is still the first `active` product whose `template` in `catalog/products.yaml` of `tl-cloud-infrastructure` is the repository name, so that value changes only after the canary has taken this release.
- **`.agents/skills/update-from-template/SKILL.md`**, **`.agents/skills/release/SKILL.md`** and **`docs/upgrading/README.md`** (#43, #41): the new name; the release skill's wording is correct in a site (#41).

### shared

- **`package.json`** (#43): `name` is `tl-product-website`. A site keeps its own name.
- **`AGENTS.md`** (#40, #41, #43): the generic work section, the release rule worded for a site, the new name.
- **`docker-compose.yml`**, **`docs/local-ports.md`**, **`docs/site-settings.md`**, **`scripts/ports.mjs`** and its test (#43): the new name. The template's own Compose project is still refused for a site, which must set its own name first.

### product

- **`README.md`** and **`src/site.config.ts`** (#43): the template's own title and sample text. Never taken by an update.

### template-only

- **`.github/workflows/template-release.yml`** (#42, #43): runs only in the template, now named `tl-product-website`.
- **`scripts/init/README.md.tmpl`**, **`site.schema.json`**, **`scripts/init-site.test.mjs`** (#43): the new name.

## Upgrade steps

1. Run `update-from-template`; it takes the `platform` and `shared` changes above. Nothing is done by hand.
2. If `package.json` still says `tl-template-website`, set `name` to the repository's name, as for v0.6.0.
3. After the canary site has taken this release and it is deployed, `tl-cloud-infrastructure` changes `template: tl-template-website` to `template: tl-product-website` in `catalog/products.yaml`. Until then a site that took this release does not find a canary; the update itself still works.
