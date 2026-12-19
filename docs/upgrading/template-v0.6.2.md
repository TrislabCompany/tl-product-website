# template-website v0.6.2

The template is now released by release-please instead of the `template-release` workflow. This changes how the template is released, not what a site contains. Nothing a site has to do by hand.

## Breaking

No.

## Requires

Nothing new.

## Changes by ownership

### shared

- **`AGENTS.md`** (#50): the release rule names release-please and conventional titles, and the `release-template` skill is gone.

### template-only

- **`.github/workflows/release-please.yml`**, **`release-please-config.json`**, **`.release-please-manifest.json`**, **`version.txt`**, **`CHANGELOG.md`** (#50): the template's release. A site never receives them.
- **`.markdownlint-cli2.jsonc`** (#52): the lint config of the template; it ignores the generated `CHANGELOG.md`.
- **`.github/workflows/template-release.yml`** and **`.agents/skills/release-template/`** (#50): removed.
