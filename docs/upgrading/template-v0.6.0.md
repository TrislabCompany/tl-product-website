# template-website v0.6.0

Every site gets its own block of local ports and a Docker Compose run. A template update now has a script, `scripts/update-from-template.mjs`, and a daily workflow that opens it as a pull request. A daily dependency audit opens an issue, `ci / ci` lints changed Markdown, and a failing `main` opens an issue. A precheck runs before a pull request. Agents get coding rules, Claude Code settings and the shared work rules. Cloudflare Web Analytics and a Turnstile form component are opt-in. The repository is licensed as proprietary, and the dependencies are updated.

How it works: [local-ports.md](../local-ports.md), [upgrading/README.md](README.md), [quality-checks.md](../quality-checks.md), [analytics.md](../analytics.md) and [forms.md](../forms.md).

## Breaking

Yes: the daily `template-update` workflow needs a setting the infrastructure must provide (the release GitHub App's variable and secret), and the update needs hand steps: a block of ports with `pnpm ports set <block>`, the type of `analytics` in `src/lib/site-settings.ts` and a new lock file (upgrade steps below). Under `0.x` a breaking release is a minor version.

## Requires

Node.js 22.23.4 or newer on a developer's machine (`astro` 7.4.14 refuses an older one); a port block for the site from the platform's port list (11 to 99); `app-workflows >= v0.6.0`, which the workflows already pin; and, for the daily `template-update` workflow only, the organisation's release GitHub App (variable `RELEASE_APP_ID`, secret `RELEASE_APP_PRIVATE_KEY`) given to the repository and the repository setting *Allow auto-merge* (without the App the workflow fails once a later release is due; without auto-merge a person merges the pull request). Docker is needed only to use `docker compose up`.

## Changes by ownership

### platform

- **`.github/workflows/template-update.yml`** (new, #30): every day, and on demand, opens the next template update as a pull request.
- **`scripts/update-from-template.mjs`** and its tests (new, #29): the routine part of a template update. The skill `update-from-template` and `docs/upgrading/README.md` describe it (#29, #30).
- **`.github/workflows/audit.yml`** (new, #28): the daily audit of the dependencies.
- **`.github/workflows/checks.yml`, `ci.yml`** (#28): lint of the changed Markdown; one issue while `ci / ci` fails on `main`.
- **`scripts/precheck.mjs`** and its tests (new, #36): `node scripts/precheck.mjs` runs what CI checks without building or testing.
- **`.claude/settings.json`** (new, #23): denies deploys with `wrangler`, tags by hand and reading `.env` files.
- **`LICENSE`** (new, #26): the proprietary licence. It replaces a site's own `LICENSE` file.

### shared

- **`ports.json`, `docker-compose.yml`, `Dockerfile`, `.dockerignore`** (new, #37): the local ports, and the site in a container as Cloudflare Pages serves it. They arrive on the template's block 10. A site that already has one of these files gets a merge with conflicts.
- **`scripts/ports.mjs`** and its tests (new, #37): `pnpm pages` and `pnpm ports set <block>`; the test fails on any port that is not in `ports.json`.
- **`astro.config.mjs`, `scripts/quality.mjs`, `scripts/ci-scope.mjs`** and tests (#30, #37): the dev server, preview and checks use the ports of `ports.json`.
- **`docs/local-ports.md`** (new) and **`docs/getting-started.md`** (#37).
- **`package.json`**: the commands `pages` and `ports` (#37); `check-dependencies.mjs` in `check:template` (#24); `license` (#26); updated `astro`, `eslint`, `typescript-eslint`, `playwright`, `wrangler`, `@lhci/cli` and overrides for `cross-spawn`, `glob`, `minimatch` and `ws` (#32).
- **`scripts/check-dependencies.mjs`** and tests (new, #24): every dependency is pinned to an exact version.
- **`eslint.config.js`** (#24): no `console` in `src/`.
- **`.claude/rules/`** (new, #24): the coding rules.
- **`AGENTS.md`**: the Role section (#25), the coding rules (#24), the work rules in `c:\tl` (#33, #34, #35, #36), local ports (#37), and that `docker compose up` runs the repository (this release).
- **`src/components/analytics/`** (#22): Cloudflare Web Analytics as a second provider.
- **`src/components/forms/Turnstile.astro`** (new, #22): the opt-in Turnstile challenge.
- **`scripts/check-browser.mjs`, `scripts/check-claims.mjs`** and tests (#22): they know the Cloudflare provider.
- **`.gitignore`** (#23, #37) and **docs** `analytics.md`, `forms.md` (new), `architecture.md`, `configuration.md`, `dependencies.md`, `quality-checks.md`, `site-settings.md`.

### product

Shown as a suggestion only.

- **`src/lib/site-settings.ts`** (#22): `analytics` takes the provider `plausible` or `cloudflare`. Step 4 below needs it.
- **`.audit-accepted`** (new, #32): the advisories the audit accepts for now.
- **`pnpm-lock.yaml`** (#32): the template's own lock file.
- **`README.md`**: local ports, analytics, forms and the licence.

### template-only

- **`scripts/init-site.mjs`**, `site.schema.json`, `scripts/init/`: a new site gets its block from `port_block` in `site.yaml` (#37). The generator of `site.yaml` must write it.
- **`.agents/skills/release-template/`**, its pointer, `docs/template-releases.md`, `template-manifest.yaml` and these notes.

## Upgrade steps

Do all of them on the update's branch, in this order. A site on v0.5.0 has no `scripts/update-from-template.mjs` yet. After the `update-from-template` skill has fetched the template's tags, you can run the target's script: write `git show refs/template/template-website/v0.6.0:scripts/update-from-template.mjs` to a `.mjs` file outside the repository (in Windows PowerShell, run it in Git Bash, so the file stays UTF-8), then run it with `node <that file> --apply --report <file>` from the repository's root.

1. Resolve the conflicts. Expect them in `package.json` (keep the site's own packages and commands, take the template's newer versions, `pages`, `ports` and the overrides together with the site's own) and where the site changed `AGENTS.md`, `astro.config.mjs` or a doc. In `astro.config.mjs` keep the import of `ports.json`.
2. Set `name` in `package.json` to the repository's name, if it still says `tl-template-website`.
3. Start the lock file from the template's: `git show refs/template/template-website/v0.6.0:pnpm-lock.yaml > pnpm-lock.yaml` (in Windows PowerShell, run it in Git Bash, so the file stays UTF-8), then `pnpm install --no-frozen-lockfile`, which keeps the template's resolved versions and adds the site's own packages. Commit it: the update does not change `pnpm-lock.yaml`, and `ci / ci` installs with `--frozen-lockfile`. A plain `pnpm install` on the old lock file resolves newer versions of the packages underneath than the template was tested with; in a trial on two sites the build then stopped with `Cannot find the built path for /src/components/EnvironmentBadge.astro`, and on one `astro check` with `this.bridge.setLastError is not a function`.
4. In `src/lib/site-settings.ts`, replace only the type of `analytics` (and its comment) with the template's, and keep the site's own settings: `git show refs/template/template-website/v0.6.0:src/lib/site-settings.ts`. The new `Analytics.astro` needs it, or `astro check` fails.
5. Take the site's own port block, from the platform's port list (11 to 99): `pnpm ports set <block>`. It writes `ports.json`, names the Compose project, and moves the ports in `docker-compose.yml`, `docs/local-ports.md`, `docs/getting-started.md` and `README.md`. It refuses while `package.json` has the template's name.

   Without this step `pnpm test` fails in `every port of this repository is the one in ports.json`, with `docker-compose.yml: name must be the repository's` and a line for each old port left in `README.md`. A site that skipped step 2 does not get the first message: with no old port in its files, its tests pass and it stays on the template's block.
6. The same test names every other fixed port in the site's own files, such as 4321 or 8788 in a script or a doc, with its file and line. Replace each with the port from `ports.json`.
7. Create `.audit-accepted` with the template's entry, its reason and expiry date (or add the entry to the site's own file): `git show refs/template/template-website/v0.6.0:.audit-accepted`. Otherwise the daily audit can fail and open an issue.
8. Optional: take the template's changes to `README.md`. For the `template-update` workflow, check what **Requires** lists for it.
9. Run `node scripts/precheck.mjs`, `pnpm exec playwright install chromium`, `pnpm test` and `pnpm test:a11y`. `playwright` is newer, so Chromium is installed again. Fix what the new checks find: a `console` call in `src/`, a dependency with a version range, or a Markdown error in a changed file.
