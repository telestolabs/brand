# Agent guide

This repo is the canonical home for Telesto Labs brand assets, usage rules and reference boards. Each brand lives in its own self-contained top-level folder; product repositories consume those folders instead of keeping copies. Repository licence is AGPL-3.0-or-later; third-party fonts keep their own licences. Repo: `telestolabs/brand`.

## Read first

- `README.md` - repository structure, ownership, licensing and versioning
- `NOTICE.md` - copyright, licence scope and trademark terms
- `<brand>/README.md` - locked assets, usage rules, tokens and history for that brand
- brand reference boards, where present - visual references, never runtime inputs

## Rules

- Keep each brand self-contained under its own top-level folder, with runtime assets at stable paths and reference material clearly separated.
- Treat locked marks, lockup rules, tokens and usage guidance as source of truth. Do not redraw, recolour or reinterpret assets; ask before changing an approved identity.
- Plan changes, new files, dependencies and folder names with the user first.
- Never copy brand assets into another repo by hand. Consumer repos depend on this repo or link here, and their docs and `AGENTS.md` should point here as canonical.
- Reference boards and history are not runtime inputs. Never import them from runtime code or include them in packages.
- Keep font files and their licence texts together. Do not relicense third-party fonts under the repository licence.
- Keep `NOTICE.md` in the repository and include it in any package that ships brand files.
- Keep public files free of personal information, secrets and local machine paths.
- Runtime, token or usage-rule changes need a semantic version bump and an immutable `vX.Y.Z` Git tag; docs, reference-board or history-only changes do not. Keep the package manifest version aligned with the tag once a manifest exists.
- Never move or reuse a published tag. Fix a release with a new patch version.
- Validate JSON, internal links and edited SVG or HTML files before committing.
- Never commit or push unless the user asks.
