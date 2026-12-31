# SpinXD Orbit brand pack

Locked **2026-12-30**. Orbit was selected from Relay round 02 after the family identity
exploration. This folder is the source of truth for the locked marks, spin shapes, colour
tokens and type tokens. [`orbit.html`](orbit.html) is the reference board for the selected
direction; it is not a runtime asset.

The family idea: **one orbit grammar, two product cuts**.

## Marks

| File | Use |
| --- | --- |
| [`marks/spinxd-viewer-icon.svg`](marks/spinxd-viewer-icon.svg) | SpinXD Viewer icon: full orbit with a pulse dot inside a dark monitor. Favicon, app icon, avatar. |
| [`marks/spinxd-viewer-icon-mono.svg`](marks/spinxd-viewer-icon-mono.svg) | Viewer icon for single-colour work on light surfaces: ink tile, cloud glyph. |
| [`marks/spinxd-viewer-icon-mono-inverse.svg`](marks/spinxd-viewer-icon-mono-inverse.svg) | Viewer icon for single-colour work on dark surfaces: cloud tile, ink glyph. |
| [`marks/spinxd-generator-icon.svg`](marks/spinxd-generator-icon.svg) | SpinXD Generator icon: the orbit runs free around a green spark, with no monitor. App icon, avatar. |
| [`marks/spinxd-generator-icon-mono.svg`](marks/spinxd-generator-icon-mono.svg) | Generator icon for light surfaces. |
| [`marks/spinxd-generator-icon-mono-inverse.svg`](marks/spinxd-generator-icon-mono-inverse.svg) | Generator icon for dark surfaces. |
| [`marks/spinxd-viewer-lockup.svg`](marks/spinxd-viewer-lockup.svg) | Primary Viewer lockup: monitor tile, SpinXD wordmark and blue VIEWER bubble, for light surfaces. Text and label are outlined. |
| [`marks/spinxd-viewer-lockup-reversed.svg`](marks/spinxd-viewer-lockup-reversed.svg) | Same lockup for dark surfaces. |
| [`marks/spinxd-generator-lockup.svg`](marks/spinxd-generator-lockup.svg) | Primary Generator lockup: spark tile, SpinXD wordmark and red GENERATOR bubble, for light surfaces. Text and label are outlined. |
| [`marks/spinxd-generator-lockup-reversed.svg`](marks/spinxd-generator-lockup-reversed.svg) | Same lockup for dark surfaces. |
| [`marks/spinxd-viewer-header.svg`](marks/spinxd-viewer-header.svg) | Compact Viewer header lockup for light surfaces. Same badge at header scale, fully outlined. |
| [`marks/spinxd-viewer-header-reversed.svg`](marks/spinxd-viewer-header-reversed.svg) | Same header lockup for dark surfaces. |
| [`marks/spinxd-generator-header.svg`](marks/spinxd-generator-header.svg) | Compact Generator header lockup for light surfaces. Fully outlined. |
| [`marks/spinxd-generator-header-reversed.svg`](marks/spinxd-generator-header-reversed.svg) | Same header lockup for dark surfaces. |

There is no separate third family icon. Where a family-level surface needs a mark, show the
Viewer and Generator icons together, or use the SpinXD wordmark with the orbit motif.

### How the pair is built

- Both icons use the same ink tile: a 64-unit grid, 2-unit padding, 17-unit corner radius.
- The shared interior is a full orbit built from two equal 130-degree arcs set point-symmetrically
  through the centre: the blue arc sweeps over the top to a rounded square at upper right, and
  the red arc sweeps under the bottom to a circle at lower left. The green centre holds a dot
  or spark.
- **Viewer** frames that orbit inside a dark monitor: an ink-800 screen with a cloud bezel and
  stand. The green centre stays a round pulse dot.
- **Generator** has no monitor. The same orbit runs free, and the green centre becomes a
  four-point generation spark.
- Both products use the same badge lockup: product tile, heavy `SpinXD` wordmark, then the
  role in a rounded product-colour bubble. Viewer's bubble is blue and reads `VIEWER`;
  Generator's is red and reads `GENERATOR`. Bubble text is Geist Mono 600 uppercase, centred
  vertically on the wordmark's cap height, with ink text for contrast. There is no underline
  rule.
- The difference is structural, not just a colour swap, so it survives monochrome and 16px
  use. The pair is checked in the icon-pair test on [`orbit.html`](orbit.html).

### Icon use and clear space

- Use the matching product icon for each product. Do not swap them at icon size.
- Minimum size: **16px** for both icons. App and favicon source: **64px**.
- Clear space around an icon: at least **1/8 of the tile** (8px at 64px, 2px at 16px).
- Use the primary colour file on both light and dark surfaces; the tile carries its own
  background. Use `-mono` on light surfaces and `-mono-inverse` on dark surfaces when colour
  is not available.
- Do not rotate, crop, stretch, add glows, change the corner radius or redraw the arcs.
- Minimum sizes: primary lockups **280px wide** (bubble label at least 10px); header lockups
  **36px high**.
- Use the `-reversed` files on dark surfaces. Keep the tile, wordmark and role bubble intact;
  do not replace the bubble with plain text or an underline.

## Spin kit

Original shapes for chrome, empty states, loading states and site accents. They are drawn
from scratch; they are not game wheel segments, lane glyphs, notes or sprites.

| File | Use |
| --- | --- |
| [`icons/spin-fan.svg`](icons/spin-fan.svg) | Three-blade fan in blue, red and green with an ink hub. |
| [`icons/spin-turn.svg`](icons/spin-turn.svg) | Quarter-turn arrow. Uses `currentColor`; inline it to tint. |
| [`icons/spin-spark.svg`](icons/spin-spark.svg) | Four-point spark. Uses `currentColor`; inline it to tint. |

Use one shape at a time. Never use the kit on the chart stage or over notes.

## Colour

The palette is shared with the gameplay stage by design. The roles keep it under control:

| Role | Value | Notes |
| --- | --- | --- |
| Ink | `#090B14` | Shell, outlines, tiles, dark page background. |
| Cloud | `#FCFBFF` | Cards, tiles in inverse mono, page surfaces. |
| Cloud page | `#F3F2F7` | Default light page background. |
| Spin Blue | `#2F9DFF` | Viewer lead, primary action, focus on dark. |
| Spin Red | `#FF4D82` | Generator lead, second orbit body, main Generator action. |
| Line Green | `#8DFF3A` | Pulse, live markers, scrubber knob, centre dot. |
| Deep Blue | `#0B63CE` | Blue type or focus on light surfaces. |
| Deep Red | `#C72C5A` | Red type on light surfaces. |
| Deep Green | `#2F7A16` | Green type on light surfaces. |

- Bright fills always hold ink text: ink on blue is 6.91:1, ink on red is 6.20:1, ink on
  green is 15.42:1. Dark-theme text (`#F7F5FC`) on ink is 18.16:1.
- Do not put cloud text on a bright fill. Use ink text on fills.
- Use deep tones for coloured type on light stock; the vibrant tones fail text contrast on
  cloud and paper.
- Chrome may share the game hues, but notes, beats, spins and scratches keep their own
  semantic colours. Never repaint stage objects with brand tokens.

## Typography

- **Archivo** for display, wordmarks and body. Variable 400-800, width 75-125%.
- **Geist Mono** for tags, labels, times and small metadata. Variable 400-600.
- Display stretch: **114%**. Display tracking: **-0.06em**. Role bubble: Geist Mono 600,
  uppercase, tracking **0.04em**.
- Both fonts are SIL Open Font License 1.1. The WOFF2 files and licence texts are in
  [`fonts/`](fonts/) and [`fonts/licenses/`](fonts/licenses/).
- The lockup and header SVG files have outlined text and do not need the fonts installed.
  Live type in the site and UI uses [`fonts.css`](fonts.css).

## Tokens

[`tokens.json`](tokens.json) is the canonical token source. [`tokens.css`](tokens.css) is
the CSS mirror and carries the same values.

- Prefix: `--sx-`.
- Primitive colours live under `--sx-color-*`.
- Light theme tokens are on `:root`; dark theme tokens override them under
  `[data-sx-theme="dark"]` or `.sx-theme-dark`.
- Product roles: `--sx-viewer*`, `--sx-generator*`, `--sx-pulse*`.
- Shape, spacing, focus and icon geometry use `--sx-radius-*`, `--sx-space-*`,
  `--sx-focus-*` and `--sx-icon-*`.
- Version: **0.1.0**. Treat changes as a brand version bump rather than an incidental
  tweak.

Minimal setup:

```css
@import "@telestolabs/brand/spinxd/fonts.css";
@import "@telestolabs/brand/spinxd/tokens.css";
```

```html
<html data-sx-theme="light">
  <!-- or data-sx-theme="dark" for dark product surfaces -->
</html>
```

## Rules

- The wordmark carries the name; the product tile carries the icon. No third product mark
  without a deliberate brand decision.
- Viewer frames the orbit in a dark monitor with a pulse dot; Generator drops the screen and
  lights a spark. Keep that rule everywhere: icons, generator panels, app icons and docs.
  Never put the monitor on Generator or the spark on Viewer.
- Lockups are badge lockups only: product tile, SpinXD wordmark, blue VIEWER bubble or red
  GENERATOR bubble. No underline rules or extra terminal symbols.
- Blue leads Viewer and primary actions; red is the second orbit body and leads Generator's
  main action; green is the pulse dot or generation spark, timing point and live marker. Green
  is not a primary action colour on its own.
- Round shapes and flat colour belong to chrome. Keep glow, blur and decorative stickers
  off the stage.
- Shared hues with gameplay do not mean shared roles. The stage keeps its own semantic
  colours for notes, beats, spins and scratches.
- Keep the unofficial disclaimer wherever the products are introduced: SpinXD Viewer and
  SpinXD Generator are unofficial and not affiliated with or endorsed by Super Spin
  Digital.

Repository copyright, licence and trademark terms are in [`NOTICE.md`](../NOTICE.md).

## History

- Family direction: "one line, two modes", chosen December 2026.
- Relay replaced the earlier Measure and Drift options as the leading family.
- Orbit (Relay round 02, option 2B) was selected on 2026-12-30.
- The product icon pair was added after selection, replacing the single shared Orbit tile.
- After review, the Viewer icon became the full orbit inside a dark monitor with a pulse dot,
  and the Generator icon became the orbit around a generation spark.
- After further review, the signature underline lockups were replaced with badge lockups:
  product tile, wordmark and a vertically centred role bubble in the product colour.
