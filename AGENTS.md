# Codex Instructions — jHal Labs Website

## Purpose and scope
This repository contains the public-facing **jHal Labs** website: app discovery, marketing information, support, and app-specific privacy policies. It is **not** an application source repository. Maintain a clean, fast, responsive, accessible static site suitable for GitHub Pages.

This is the primary repository for **jhallabs.com**, the catalog and support site for jHal Labs software. The games catalog features Circuit Shift, NineRally Sudoku, WordSearch Rally, and Dice Rally. **NetStudy: Enterprise** may be added when its published details and placement are confirmed.

Maintain the established **`<jHal /> Labs`** branding and the existing visual style unless the user explicitly requests a redesign.

## Read first
1. Inspect the current repository tree, branch, and pending changes. Read `README.md` if present. Use the checkout to confirm the current layout.
2. Inspect the relevant pages, stylesheets, and deployment workflow before editing.
3. Look for newer instructions or a data-sync process already introduced in the repository; extend them rather than creating competing systems.
4. Keep changes narrow and reviewable. Do not make a broad redesign, change URLs, or publish simply because you were asked to update an app listing.

## Repository map
- `index.html` — studio homepage and links to the games catalog, support, and privacy policies.
- `games/index.html` — games catalog, app cards, and App Store links.
- `assets/styles.css` — studio homepage styles.
- `assets/games.css` — styles for the games catalog, support, privacy, and 404 pages.
- `support/index.html` — shared support page at `/support/`.
- `privacy/index.html` — privacy policy index at `/privacy/`.
- `privacy/ninerally-sudoku.html`
- `privacy/wordsearch-rally.html`
- `privacy/circuitshift/index.html` — Circuit Shift policy at `/privacy/circuitshift`.
- `privacy/word-scramble-rally.html` — unlisted policy retained for existing links.
- `privacy/dice-rally.html`
- `404.html` — fallback page.
- `.github/workflows/static.yml` — deploys a static GitHub Pages artifact from the `main` branch.

This site uses plain HTML and CSS. Keep it compatible with static GitHub Pages hosting. Do **not** introduce a framework, backend, dependency manager, database, remote API dependency, or paid service without a clear need and approval.

## Related app repositories and metadata
Use `docs/app-info.json` from each app repository as the starting point for marketing data. Verify which features shipped before describing them on the site.

Current local workspace layout:

```text
JHalLabs/
  Games/
    NineRally_Sudoku/docs/app-info.json
    WordSearchRally/docs/app-info.json
    DiceRally/docs/app-info.json
  StudyApps/
    NetStudyEnterprise-v1.4/docs/app-info.json
  Website/
    jhallabs.com/         <-- this repository
    jhalcomb.github.io/   <-- legacy games site
```

Metadata paths are relative to the workspace root shown above. Confirm actual paths and access before using sibling repositories. Use **WordSearch Rally** in public copy. Its internal Xcode project and target use `WordRally`.

If sibling repositories cannot be read from the current Codex working environment, explain that limitation and use the checked-in website catalog or ask for access to the appropriate parent folder. **Never invent metadata** or claim to have inspected a repository that was not accessible. Cloud Codex and local Codex may have different filesystem/repository access.

## App-catalog update procedure
When asked to add an app, refresh listings, or synchronize the site with jHal Labs applications:

1. **Inventory available sources:** current site, `docs/app-info.json` in each accessible app repository, and any existing website-side manifest/catalog or sync tooling.
2. **Cross-check user-facing claims:** where available, inspect current app README, source, Xcode target settings, and release notes. Treat `release.status: "unverified"`, `null` URLs, and absent screenshots as *unknown*, not evidence of a release or a missing feature.
3. **Keep a common schema:** prefer the fields already used by `app-info.json` (`schemaVersion`, `slug`, `name`, `category`, `type`, `tagline`, `description`, `features`, `platforms`, `modes`, `multiplayer`, `links`, `assets`, and `release`). Preserve `slug` stability when it is used in URLs. Do not silently change upstream schema.
4. **Update only website-owned artifacts:** app cards, descriptions, category/navigation pages, image references, support links, and privacy-index links as necessary. If a centralized website catalog is introduced, store a generated/static copy inside the website repository and document how it is refreshed.
5. **Never assume synchronization is automatic:** GitHub Pages cannot directly fetch neighboring local Git repositories at runtime. A manual copy, pre-deployment script, or explicitly configured GitHub Actions sync is required. Do not add cross-repo CI secrets, personal tokens, external permissions, or publishing automation without explicit approval.
6. **Report what changed and what remains unverified:** list new/updated apps, URLs, status claims, blocked file access, and missing assets.

Use the actual app's **public display name** in website copy. Descriptions must be concise and accurate; do not advertise speculative features, release dates, price, supported devices, local-multiplayer limits, or certifications.

## App-specific marketing guardrails
- **NineRally Sudoku:** shared Sudoku puzzles, solo/nearby multiplayer and iPhone/iPad as supported by the **current** build; verify competitive rules and player counts before claiming them.
- **WordSearch Rally:** word-search game (not crossword); use the public name **WordSearch Rally** even if project files say `WordRally`. Verify the currently shipped themes, difficulties, modes and number of players.
- **Circuit Shift:** solo circuit puzzle game for iPhone. Verify the App Store listing before adding a download link.
- **Dice Rally:** five-dice game, Classic/Advanced options, solo and nearby multiplayer; **four players total**, not four *additional* players. Verify mode details and supported devices against the release build.
- **NetStudy: Enterprise:** technical study app focusing on the **CCIE Enterprise Infrastructure v1.1** blueprint. Clearly identify it as an **independent study tool, not endorsed by or affiliated with Cisco**. Do not imply official questions, guaranteed exam success, or current paid/free tiers unless verified. Check the published app's question count and platform support before advertising them.

For every app, use an actual App Store product URL only when verified. If the app is not confirmed live, use accurate neutral wording instead of an invented download link.

## URLs, domain names, support, and privacy
- Use `https://jhallabs.com/` for new public URLs. Cloudflare manages DNS, and GitHub Pages hosts the site. Check live HTTPS and route availability before handing out a URL as ready to use.
- Use `/games/` for the catalog and `/support/` for shared app support. Preserve existing per-app policy paths and link active apps from `/privacy/`. Use root-relative internal links and absolute canonical URLs on `jhallabs.com`.
- Preserve the existing `games.jhallabs.com` and historical `jhalcomb.github.io` URLs during the migration. App Store Connect and installed app builds may still reference them. Before retiring the legacy site, verify that old deep links reach their corresponding pages.
- The published support address in the site source is `support@jhallabs.com`. Confirm any change before updating it across the site.
- Privacy-policy language must match the **actual app build and third-party SDK behavior**. Don't claim 'no data collected,' 'offline only,' or 'no analytics' based only on marketing metadata. Flag unverified privacy claims for user review; don't invent legal disclosures.

## Design and content quality
- Reuse the site's existing typography, spacing, color palette, card pattern and responsive layout; keep consistent jHal Labs branding across games and non-game apps.
- Maintain readable headings, text contrast, keyboard accessibility, focus states, semantic markup, and useful image alt text.
- Test narrow phones, larger phones, tablets and desktop widths. Avoid card overflow, broken navigation and empty/oversized sections when the app count changes.
- Optimize images for sensible size and loading; keep original asset usage rights in mind. Do not fabricate screenshots, ratings, reviews, downloads or awards.
- Prefer simple static pages over JavaScript-heavy interactive UI when static content meets the goal.

## Validation before handing off
From the website repository root, when tools are available:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Inspect the homepage, games catalog, shared support page, privacy index, and any changed policy at `http://127.0.0.1:8000/`. Check the following:

- Verify internal links, canonical URLs, and referenced assets. Check `404.html` as well.
- Review responsive layouts and keyboard navigation manually or with a browser if available.
- Check that no placeholder App Store link is presented as live, and every product claim matches verified metadata.
- Validate any JSON catalog with `python3 -m json.tool <file>` and any new sync script in a non-publishing/dry-run mode.
- Review `git diff --check` and the full diff for accidental changes before asking to deploy.
- If CI, browser, DNS, Xcode, app repositories or a live domain are inaccessible, state which checks were not performed. Never report deployment or link availability as verified without checking.

## Change boundaries and deliverables
- Do **not** edit sibling app source, their app metadata, GitHub repository settings, DNS, App Store Connect, or Cloudflare from a website-only request unless explicitly authorized.
- Do **not** commit, push, merge, deploy, add/rotate credentials, or change custom-domain configuration without an explicit request.
- Favor small patches preserving existing user content and link stability. Summarize affected files, data sources, verification status, and any required follow-up before the user publishes.
