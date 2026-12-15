# Project memory

Standalone browser explainer for arXiv:2610.07152 (Kiato, Lipschultz, Kalogera et al. — Galactic BHs with POSYDON).

## Deliverable

- Single self-contained file: `index.html` (HTML + CSS + canvas JS, no build step).
- Serve locally (e.g. `python3 -m http.server 8765`) and open `/` or `/#galaxy`.

## Site themes

Two themes via `data-theme` on `<html>` + CSS variables. Light = former slate; dark = former observatory.

| Theme | Feel |
|-------|------|
| `light` (default) | Cool gray paper, navy accent |
| `dark` | Charcoal night mode, soft gold accent |

- Picker in the hero (`#theme-picker`); choice persists in `localStorage.siteTheme`.
- Anti-FOUC snippet in `<head>` applies the saved theme before paint (migrates old `slate`/`parchment`/`cedar` → `light`, `observatory` → `dark`).
- Viz canvases/SVGs follow theme via `--viz-*` CSS vars + `vizColors()` / `refreshThemeVisuals()` (kick, flow, channels, CE, galaxy, microlensing).
- Easter: after 3 theme toggles, **Super dark** appears — 3s black veil (`#super-dark-veil`), not a saved theme.

## Content editing (Obsidian vault)

- Vault path: `vault/` (open that folder in Obsidian).
- Chapters: `vault/chapters/*.md`; hero/footer: `vault/00 Home.md`; how-to: `vault/00 Workflow.md`.
- Glossary tips are individual notes in `vault/Glossary/*.md` (index: `vault/Glossary.md`). Edit note body for hover text; link from chapters as `[[Term]]` or aliases (`[[XrB]]`, `[[CE]]`, …).
- `apply_vault.py` resolves those wikilinks into site `.tip` spans using the note body.
- Obsidian hotkeys/plugins/themes/snippets synced from `~/notes/obsidianNotes` (plugin `data.json` gitignored; `semantic-auto-linker` not committed — bundled API key).
- Nested tips: site builds a glossary from all `.tip[data-tip]` terms and linkifies matches inside open tip bubbles (hover MESA inside POSYDON). Skips the open tip’s own label and any glossary aliases that share the same tip text (e.g. periods ↔ period). Per-instance suppress via vault `[[term]]{no-nest:a,b}` → `data-tip-no-nest` (e.g. first §01 “black holes” skips remnant/supernova).
- Inline `~~strike~~` round-trips: python `md_inline_to_html` → `<del>` for prose/footnotes, JS `formatTipInline` converts `~~…~~` in tip text (markers are preserved in stored tip text like `**bold**`); export converts `<del>` back to `~~…~~`.
- Footnotes: Obsidian `[^id]` / `^[inline]` in chapter markdown ↔ site `.fn-ref` + `.footnotes` section (round-trip via apply/export). Hover/focus on a superscript previews the note in the same tip bubble UI by cloning the authored `.fn-text` markup (ids/backlinks stripped), so vault links and formatting inside a footnote (e.g. `[[Z⊙|1Z⊙]]`) stay linked in the popup exactly as in the Notes list; click still jumps to the footnote. Plain-text tip linkify must not use `\b` guards: symbol-ending terms (`Z⊙`, `Z☉`, `M☉`) never match `\b`, and coefficient digits (`1Z⊙`, `0.45Z⊙`) kill the leading boundary; `linkifyGlossary` guards on `[A-Za-z0-9_]` instead.
- Figure blocks only sync **cap / title / hint** — do not add/remove `:::figure` blocks without updating vault + docs.
- Apply vault → site: `python3 scripts/apply_vault.py`
- Resync site → vault (overwrites `chapters/` + Home + regenerates Glossary): `python3 scripts/export_to_vault.py`
- Shared logic: `scripts/content_lib.py`

## Visualization docs (required)

- Index: [`visualizations/README.md`](visualizations/README.md)
- Per-figure notes: `visualizations/{flow,kick,wind,ce,galaxy,micro}.md`
- Cursor rule: `.cursor/rules/visualizations.mdc` — **read the matching doc before editing a viz; update it + this MEMORY when behavior changes.**

| Figure | Doc | Status |
|--------|-----|--------|
| Formation flowchart `#flow` | [flow.md](visualizations/flow.md) | Active |
| Natal kick orbit | [kick.md](visualizations/kick.md) | Active (+ Default reset; KaTeX readout; timeline pause/jump) |
| M_ZAMS→M_BH `#wind` | [wind.md](visualizations/wind.md) | Hidden with §05 `#channels` |
| CE α toy | [ce.md](visualizations/ce.md) | Hidden with §06 `#ce` |
| Galactic seeding `#galaxy` | [galaxy.md](visualizations/galaxy.md) | Active |
| Microlensing `#micro` | [micro.md](visualizations/micro.md) | Active (3D+2D stacked) |
| BH lens gag (`data-effect="lens"`) | [lens.md](visualizations/lens.md) | Active (glossary easter egg) |
| Tip-nest singularity (10 deep) | [tip-singularity.md](visualizations/tip-singularity.md) | Active (glossary easter egg) |
| Small eggs (orbit / Sgr stare / super-dark / name confetti) | [easter-eggs.md](visualizations/easter-eggs.md) | Active |
| Fiducial demographics `#demo` | — | **Removed** (flowchart replaces it) |

## Paper concepts covered

- Natal kicks / Blaauw mass loss / bound vs disrupted binaries (kick orbit interactive + Default button).
- Census: interactive formation-channel flowchart (`#flow`) only — demographics bar stack `#demo` removed.
- Observe: single-lens microlensing (`#micro`) — 3D Roman→lens→source (orbit/zoom/fullscreen) + 2D lens plane + light curve with Gaudi-style `A = (μ₊+μ₋)/source` fraction; Roman BH-BH prose follows.
- Channel demographics (~4e8 BHs; mostly isolated today).
- Wind-driven vs stable MT (~13 M☉ feature), CE efficiency.
- Galactic seeding (§II.3): POSYDON survivors → MW components → orbit integration → kick → present-day catalog hooks.

## Galaxy viz (`#galaxy`) — summary

See [visualizations/galaxy.md](visualizations/galaxy.md) for full detail.

- Examples Mild / Typical / Strong; drag camera; scroll zoom; maximize-icon fullscreen on `#gal-stage`.
- `KMS_MYR_TO_KPC = 0.001022712165`; flat Vc ≈ 220; idle spin after 5s or at 100%.

## Microlensing viz (`#micro`) — summary

See [visualizations/micro.md](visualizations/micro.md) for full detail.

- Layout: stacked full-width (3D above, 2D below) at all widths; stage aspects 11/4 (3D) / 3/1 (2D, weighted taller for larger major/minor images) + pane labels overlaid in stage corners keep the figure ~990px tall at desktop width (fits a 1020px viewport); pitch 0…π/2; zoom 0.75–1.55; FS maximize icon. Gaudi `A` fraction glyphs sit inside the light-curve plot top-left, raised clear of the curve (no reserved pad strip).
- Labels: lensing black hole / source star / Roman; brightness·time axes; inset curve on 3D.
- Light-curve `A` fraction uses live mini major/minor limbs (shared Einstein scale with source disk).

## Hidden chapters (parked)

- `#channels` and `#ce` are `display: none`, labeled “Parked”, and omitted from the TOC. Visible chapters renumber 01–07 (galaxy→05, observe→06, takeaways→07). Vault files + HTML kept for a later return.

## BH lens gag — summary

See [visualizations/lens.md](visualizations/lens.md) for full detail.

- Nested tip **“weird things with light”** (`effect: lens` in glossary) inside the black-holes tip.
- Hover → instant tiny cursor BH + word ghosts; ~1.2s dwell → pinned focus; exit via hint click or Esc.
- UI chrome stays put; copy turns transparent and ghosts peel toward the cursor. BH eats overlapping words and grows from feeding after a natural size plateau.
- Photon ring near the outer horizon rim; scroll locked while active; eat-everything → “well that was awfully rude”.

## Tip-nest singularity — summary

See [visualizations/tip-singularity.md](visualizations/tip-singularity.md).

- Open glossary tips **10 deep** → tips converge (tilted) + shrink to a speck, then BH forms; page ghost-pull (~**8s**, stronger near the hole) clears the screen; BH shrinks to a point; black → 0.85s → cartoon twinkle; page returns after **3s** void. Cursor stays until blackout.
- Separate overlay from the lens gag; exits lens first if both would conflict.

## Writing / UX conventions

- Casual copy, no em dashes.
- Hover-every-tip thanks (`#tip-thanks`, “thank you for reading everything :)”): session-only distinct-tooltip tracking with a brief pill on the last one; not tally-counted — see [easter-eggs.md](visualizations/easter-eggs.md).
- Type: base/body font is Schibsted Grotesk; italics everywhere are true italics in the same family (Google Fonts URL loads italic faces for Schibsted Grotesk and IBM Plex Mono — do not drop the `ital` tuples or italics fall back to synthetic oblique). `<em>` must not swap families (the old `.prose em` Newsreader serif swap was removed as jarring); Newsreader is headings/display type only.
- Hover glossary tips via `.tip[data-tip]`. Rich tips use glossary frontmatter `deep: id` → `.tip-deep`: **large hover tip** with live orbit viz + full note; top-right maximize icon opens the focus panel (see `binary stars` / `visualizations/binary-stars.md`).
- Tip frontmatter `effect: lens` wires the BH lens gag (see [lens.md](visualizations/lens.md)); `image:` tips show a figure in the bubble (e.g. Crescent Nebula under Wolf-Rayet; XRB under X-ray binaries; astronomer periodic table under metallicity → “everything heavier than helium”); `viz: gw` shows the pannable 3D GW mesh (Gravitational-wave — [gw-tip.md](visualizations/gw-tip.md)); `viz: envelope` shows a stellar core+envelope cutaway ([envelope-tip.md](visualizations/envelope-tip.md)); `viz: common-envelope` shows two cores in a shared envelope ([common-envelope-tip.md](visualizations/common-envelope-tip.md)); `viz: mw-components` shows bulge/disk/halo ([mw-components-tip.md](visualizations/mw-components-tip.md)); `viz: eccentricity` shows e=0 vs e=0.5 binary orbits ([eccentricity-tip.md](visualizations/eccentricity-tip.md)); `viz: supernova` shows a looping core-collapse schematic ([supernova-tip.md](visualizations/supernova-tip.md)).
- Teaching-faithful schematics, not raw POSYDON dumps.
- Fullscreen controls use maximize / exit icons (not the word “Fullscreen”).

## Workflow (agent)

- When a chunk of work is clearly done: **commit** with a concise why-focused message, then **push** to `origin`.
- Keep this `MEMORY.md` **and** the relevant `visualizations/*.md` updated when behavior, controls, physics constants, or scope change.
- Do not commit `verify/` screenshots or secrets.

## Repo

- GitHub remote via `gh`; default branch `main`.
- Primary artifact to review: `index.html`.
