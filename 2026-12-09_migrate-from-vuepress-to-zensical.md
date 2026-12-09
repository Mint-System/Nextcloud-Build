---
commit_ref: e408414f1273f5621a33d31e398eb43594e0ed03
title: "Migrate from Vuepress to Zensical"
author: "Janik von Rotz <login@janikvonrotz.ch>"
session_id: 01a25b8d-31d1-75e5-8f84-1a8144f294a4
action: execute
state: completed
date_completed: 2026-12-09
harness: pi
provider: mistral
model: deepseek-v4-1-flash-1017
sandbox: nono (pi profile)
input_tokens: 47066
output_tokens: 19315
---

# Migrate from Vuepress to Zensical

Note: @Clanker refers to the "ai agent" (you) who is working on this prompt file.

@Clanker when working on this prompt file, make sure to:

- Read the `AGENTS.md` to get an understanding of the project
- Read task section and prepare a list of todos
- Update the todo list while working on task

@Clanker When task is completed set frontmatter state to review. If you have access to session info add token count and session id. Prompt the author to verify the results.

## Task

Convert this project from Vuepress to Zensical.

Remove the Vercel badge. Remove the Nextcloud logo in the README.md (logo is ok).

See `~/Ansible-Build/tmp/prompt-log/2026-11-04_migrate-from-vuepress-to-zensical.md` for reference.

## Worklog

Summary of the Vuepress → Zensical migration:

**Remove Vuepress**
- Deleted `.vuepress/`, `package.json`, `package-lock.json` and `pnpm-lock.yaml`.
- Removed the `*-vuepress` help rows and functions from `task`.

**Zensical setup**
- Added `init/dev/build/serve-zensical-docs` help rows; ran `./task init-zensical-docs` (zensical 0.1.6).
- `zensical.toml` builds `docs` → `site`, top tabs (Home, Usage, Mint System GmbH), footer links Mint System GmbH, `site_url = https://nextcloud.build/`.
- `.github/workflows/docs.yml` runs `./task prepare-docs` before the build.

**Docs content**
- `prepare-docs` links `docs/index.md` → `../README.md` and `docs/logo.png` → `../logo.png` (both gitignored).
- `docs/usage.md`: Docker workflows (start, remove) plus a Commands section documenting occ, show-config, config copy, install-pgloader/run-pgload, helper scripts and the Zensical commands.
- README trimmed to a short Usage section pointing to the Usage page, plus a Documentation section and the `uv` requirement.

**Logo**
- Official Nextcloud cloud and blue tile (`core/img` upstream) as `docs/assets/logo.svg` (header) and `docs/assets/icon.svg` (favicon), one asset for both colour schemes.

**Plausible, nav button, clean URLs**
- `docs/javascripts/extra.js` injects Plausible with `data-domain = nextcloud.build`.
- `docs/stylesheets/style.css` styles the Mint System GmbH nav tab as a teal button.
- Pages are served as clean URLs (`/`, `/usage/`).

**Task sections**
- `task` grouped into Docker, Nextcloud, Database, Zensical and LLM sections with matching function headers (as in `Keycloak-Build`); `install` renamed to `install-pgloader`.

**README**
- Removed the Vercel badge and the Nextcloud logo image (Matrix badge and `logo.png` kept).

**Verified**
- `./task prepare-docs && ./task build-zensical-docs` → "No issues found"; sitemap lists `https://nextcloud.build/` and `https://nextcloud.build/usage/`.

@Clanker If author confirms results set frontmatter state to completed, otherwise to aborted. Update date, harness, sandbox, provider and model. If you have access to session info update token count. Finally, update the changelog with the most important changes.
