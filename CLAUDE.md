# Mast for Astro

Mast is a minimal, component-first CSS framework. This repo is its Astro
edition plus the style-guide site that documents it. Guiding principle:
**as little abstraction as possible** — prefer deleting a layer over
adding one.

## Commands

- `npm run dev` / `build` / `preview`
- `npm run check` — typecheck .astro files (must stay at 0 errors)
- `npm run format` — prettier
- `npm pack --dry-run` — what ships to npm (the `src/`, `bin/`, `docs/`
  and `mast-build` skill; never `site/`)

## Architecture

`src/` is the framework and exactly what ships to npm as `@nocodesupplyco/mast-astro`
(`package.json` `files`/`exports`). `site/` is the style-guide site
(Astro `srcDir`), which imports the framework by package name
(`import { Section } from "@nocodesupplyco/mast-astro"`) exactly as a consumer project
does. `src/` never imports from `site/`.

- `src/styles/` — the framework CSS in cascade layers
  (tokens → base → layout → typography → components → utilities).
  `tokens.css` is the theme: colors, fonts, and fluid min/max pairs at
  the top are the editable surface; the generated clamp() formulas at the
  bottom are never edited by hand. No fonts: the site loads General Sans
  in `site/styles/site.css`; consumers load their own.
- `src/components/` — typed .astro components, re-exported by
  `src/index.ts`. Interactive components carry their own `<script>`
  import (Astro dedupes per page and only ships JS for components
  actually used). Imports inside `src/` are relative (no `@/` alias,
  which wouldn't resolve from `node_modules`).
- `src/scripts/` — self-initializing vanilla TS modules. Each exits
  early when its elements aren't on the page. Attribute APIs
  (`data-accordion`, `data-tabs-*`, `data-slider`, `data-video`,
  `data-theme-toggle`) match the upstream Webflow Mast scripts in
  `nocodesupplyco/mast`. The marquee (`data-marquee-*`) is CSS-only —
  no script.
- `src/dials.ts` — the expression layer above tokens: token dials
  (`--dial-*`, derived from in tokens.css) and choice dials (read via
  `getChoices()`, mostly by the section recipes in
  `src/components/recipes/`). The example pages at `/examples/*` are
  built only from recipes.
- `site/tuner/` — `/tuner`, dev only, in three phases: Details (token
  controls listed in `details.ts`, saved to tokens.css), Expression
  (dials, saved to `src/dials.ts`), and Training (pages in
  `site/training/pages/` served at `/training/*` in dev, with section
  comments saved to `site/training/feedback.json`; an agent picks them up
  live with `npm run tuner:listen` and closes them with
  `npm run tuner:done`). It lives in `site/`, so nothing in it ships.
  See `docs/dials.md`.
- `bin/mast-astro.mjs` — `npx @nocodesupplyco/mast-astro init`: writes a consumer's
  `src/styles/theme.css` from the editable top of `tokens.css`, and
  installs the `mast-build` skill into their `.agents/skills/`.
- `site/` — `pages/`, `layouts/SiteLayout.astro` (BaseLayout + this
  site's name, fonts, favicons), `components/` (logo, demo nav/footer,
  style-guide nav), `styles/site.css` (fonts + overrides) and
  `styles/styleguide.css` (doc chrome, imported only by style-guide
  pages). `@/` resolves to `site/`.
- `site/content/blog/` — the demo blog as an Astro content collection:
  one Markdown file per post, schema-validated by `site/content.config.ts`
  (this repo's stand-in for Webflow's CMS collections). Image frontmatter
  stores a base name (`post1`); `site/lib/blog.ts` derives srcsets.
  Detail pages render at `/blog/[slug]`.

## Conventions

- **Classes are the styling API; components exist for structure and
  behavior.** Structural components (`Section`, `Row`, `Col`,
  `ContentWrap`, `Spacer`, `Divider`) emit minimal DOM with the Mast
  classes; text is plain HTML (`<h2 class="h1">`, `<div class="rich-text">`,
  `<div class="eyebrow cc-rule">`). There are intentionally NO wrapper
  components for headings, rich text, or eyebrows.
- The grid is **desktop-first**: `col-N` / `col-lg-N` are the desktop base;
  `col-md-*` / `col-sm-*` / `col-xs-*` apply at that breakpoint _and below_
  (the reverse of Bootstrap/Tailwind). Custom CSS uses `max-width` queries.
  Column count is the site-wide `--grid-columns` token (12 default, ≤ 16).
- Variant classes are `cc-*`; utilities are `u-*` and always win (last
  layer). No `!important` outside of documented exceptions.
- Theming is `light-dark()` + `color-scheme`. Never branch on a theme
  class in CSS — add a token in tokens.css instead.
- Icons are Phosphor SVGs inlined at build time via `<Icon name="…">`
  (`@phosphor-icons/core`); there is no icon font.
- When changing framework CSS, check the rendered result yourself:
  build, screenshot, compare (light, dark, and 390px mobile).
  `playwright-core` is in devDependencies for exactly this — drive the
  preview server headlessly and screenshot/measure pages. The original
  Webflow export is no longer vendored here; compare against the live
  Mast style guide, or retrieve the export from git history
  (`git show d563d79:reference/...`).

## Agent skills

Skills live in `.agents/skills/` (the cross-agent convention), with
`.claude/skills/<name>` symlinked to each so Claude Code finds them too —
one source of truth, two discovery paths. `AGENTS.md` is likewise a
symlink to this file. See `.agents/skills/README.md`.

- `mast-build` — the rules where Mast diverges from ordinary web practice,
  pointing at `docs/` for depth. Read it before writing markup or CSS.
- `mast-migrate` — converting a Mast for Webflow site or export into this
  project.
- `mast-tune` — setting the overall expression with dials, translating a
  brief into dial positions, and adding new dials.
- `mast-design` — this project's trained layout taste. Read it before
  composing any page or section.
- `mast-train` — the training loop: generate pages, read the tuner
  comments, distill them into `mast-design`.
