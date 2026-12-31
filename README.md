# Telesto Labs brand

Canonical home for Telesto Labs brand assets, usage rules and identity history. Each brand lives in its own top-level folder so products consume one brand without pulling in another.

The repository is public so products and contributors can reference the same source and history. Telesto Labs maintains it and controls releases; product repos consume these files instead of copying assets into their own trees.

## Structure

Each brand folder is self-contained and follows the same shape:

```text
<brand>/
  README.md      locked identity, usage rules and history
  tokens.json    canonical design tokens, when the brand uses them
  tokens.css     CSS mirror of the token values
  fonts.css      webfont face rules
  fonts/         webfont files and their licence texts
  marks/         shipping logos, lockups and icons
  icons/         supporting reusable shapes
```

Not every brand needs every folder, but runtime assets stay at stable paths inside its own folder. Reference boards or other non-shipping documents may sit alongside a brand, but builds and packages must not require them.

## Brands

- **SpinXD Orbit** - `spinxd/`, with the guide in [`spinxd/README.md`](spinxd/README.md) and the reference board in [`spinxd/orbit.html`](spinxd/orbit.html).

The Telesto Labs house brand is planned for later.

## Installing

The repository is consumed as a GitHub dependency pinned to a release tag. It is not published to the npm registry.

```json
{
  "dependencies": {
    "@telestolabs/brand": "github:telestolabs/brand#v1.0.0"
  }
}
```

Run `npm install` and commit `package-lock.json`. Normal installs and CI keep using `npm ci`; the lockfile pins the resolved commit. The package version mirrors the Git tag, but the tag is what npm resolves.

Use package paths for runtime files:

```css
@import "@telestolabs/brand/spinxd/fonts.css";
@import "@telestolabs/brand/spinxd/tokens.css";
```

```ts
import tokens from "@telestolabs/brand/spinxd/tokens.json";
import viewerIcon from "@telestolabs/brand/spinxd/marks/spinxd-viewer-icon.svg";
```

Fonts, marks and icons are available under `@telestolabs/brand/spinxd/fonts/`, `.../marks/` and `.../icons/`. Reference boards such as `spinxd/orbit.html` are not included in installed packages.

To update later, change the tag, run `npm install`, and commit the updated lockfile. Never move or reuse a published tag; ship changes as a new `vX.Y.Z` tag.

## Using a brand

- Treat this repository as the source of truth. Do not fork or hand-copy marks, tokens or fonts into another repository.
- Point consumer documentation and `AGENTS.md` files here for canonical usage rules.
- Consume runtime files from the installed package or a documented local path; never link a build to a reference board or other non-shipping document.
- Telesto Labs maker credit is plain text in product docs, sites and app credits. Do not put it inside product marks, lockups or embedded product chrome.
- Keep each brand's fonts and licence files together. Fonts can carry their own licences, independent of this repository's licence.

## Licensing

- Repository contents are licensed under AGPL-3.0-or-later unless a file states otherwise. See [`LICENSE`](LICENSE).
- Third-party fonts keep their own licences, included next to the files in each brand's `fonts/` folder.
- Copyright, licence scope and trademark terms are set out in [`NOTICE.md`](NOTICE.md). Only Telesto Labs maintainers publish packages from this repository.

## Versioning

Brand releases use semantic versioning and immutable Git tags named `vX.Y.Z`. Consumers pin a tag and choose when to update. Changes limited to documentation, reference boards or history do not need a new release; runtime asset, token or usage-rule changes do.

- Patch: fixes that do not change intended use.
- Minor: backwards-compatible additions.
- Major: changes that break consumers.
