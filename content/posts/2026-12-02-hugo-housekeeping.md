---
title: "Hugo housekeeping"
slug: hugo-housekeeping
date: 2026-12-02T12:00:00Z
lastMod: 2026-12-02T12:00:00Z
draft: false
author: yearluk
origin: hugo
description: "Clearing out dead config, fixing a broken template and getting the old Hugo site building again."
categories:
- Tech
tags:
- hugo
- maintenance
---

The old site has been sitting still since November 2020, apart from the occasional poke. This week it got a proper tidy-up, mostly removing things that had stopped doing anything and fixing the one thing that was stopping it from building.

## What went

- **Forestry.** The old git-based CMS configuration (`.forestry/`) has not been used in years; Forestry itself is long gone.
- **`i18n-old/`.** Superseded translations, no longer read by anything.
- **`netlify.toml`.** The site has been on GitHub Pages for a long time.
- **`themes/meme`.** An unused theme submodule, still listed in `.gitmodules` long after it stopped being checked out.
- **Dead partials.** `search-form.html`, `search-index.html` and `footer-from-theme.html` were no longer included anywhere.

## What was broken

The `layouts/partials/logo.html` override had two problems. Four expressions read `with.Site.Params...` rather than `with .Site.Params...`, and the file ended with a commented-out block containing an unmatched `{{ end }}`. Under Hugo 0.169 that makes the template fail to parse:

```
error building site: html/template:_partials/logo.html: {{if}} branches end in different contexts
```

That is why the "Build and deploy" workflow had been failing since 20 November: the site you have been reading is the last good deployment, not the current branch.

The partial is fixed, the dead comment is gone, and `hugo` now builds the full site locally (820 English pages, plus the French and Italian translations and the redirect aliases).

## Still to do

The repository builds, but GitHub Pages is still configured to build from the branch rather than from the Actions workflow. Until that setting is switched to **GitHub Actions**, a push will not publish the new build. That is a dashboard change, not a repository one.

The Astro replacement lives elsewhere now; this site stays as the archive.
