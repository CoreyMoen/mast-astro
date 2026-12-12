# Mast Framework for Astro (beta)

Bring the entire [Mast](https://nocodesupply.co/mast) framework to a modern Astro codebase: the fluid design-token system, the flex column grid (12 columns by default, configurable), light/dark theming, and every interactive component (accordion, modal, tabs, slider, marquee, inline video, theme toggle, nav) — with no Webflow runtime, no jQuery, no GSAP, and no icon font.

Mast's philosophy carries over unchanged: **as minimal and easy to learn as possible**, while following practices that scale naturally to bigger sites.

## Install

Add Mast to an Astro 7 project:

```sh
npm install @nocodesupplyco/mast-astro
npx @nocodesupplyco/mast-astro init   # writes src/styles/theme.css + installs the agent skill
```

```astro
---
import {
  BaseLayout,
  Section,
  Row,
  Col,
  Button,
} from "@nocodesupplyco/mast-astro";
import "../styles/theme.css";
---

<BaseLayout title="Home" siteName="Acme">
  <Section>
    <Row>
      <Col size={6}><h1>Hello</h1><Button href="/start">Start</Button></Col>
    </Row>
  </Section>
</BaseLayout>
```

Your theme lives in `theme.css`, so `npm update @nocodesupplyco/mast-astro` brings in
framework fixes without touching your colors, type, or grid. The full walk
through is in [Getting started](docs/getting-started.md).

## Develop this repo

```sh
npm install
npm run dev      # the style-guide site at localhost:4321
npm run build    # static build to dist/
npm run check    # typecheck .astro files
npm run format   # prettier
```

Requires Node 22.12+.

## The mental model

Two rules cover almost everything:

1. **Classes style structure.** Layout and text use plain HTML with Mast classes — `.section`, `.container`, `.row`, `.col-4`, `.eyebrow`, `.rich-text`, `.paragraph-lg`, `.u-*` utilities. What you write is what ships; there are no hidden wrapper divs.
2. **Components carry structure and behavior.** Typed Astro components exist where they encode real markup or JavaScript: the structural set (`Section`, `Row`, `Col`, `ContentWrap`, `Spacer`, `Divider`) and the behavioral set (`Button`, `Card`/`CardBody`, `Icon`, `Img`, `Accordion`, `Modal`, `Tabs`/`TabPane`, `Slider`/`Slide`, `Marquee`, `InlineVideo`, `ThemeToggle`, `Nav`/`NavDropdown`/`NavBanner`, `Footer`, `Form`/`Field`/`Choice`, plus `BaseLayout` / `BaseHead` for the page shell and document head). Their props are intentionally small and enumerated, so both a beginner and an AI agent get autocomplete, validation from `astro check`, and no way to drift out of the system.

```astro
<Section theme="alt" animate>
  <Row justify="center">
    <Col size={8}>
      <ContentWrap align="center">
        <div class="eyebrow cc-rule">Lorem ipsum</div>
        <h1>A simple header</h1>
        <div class="rich-text"><p>Fluid, themable, component-first.</p></div>
        <Row gap="button" justify="center">
          <Col size="shrink"><Button href="#">Button</Button></Col>
          <Col size="shrink"
            ><Button href="#" variant="secondary">Button</Button></Col
          >
        </Row>
      </ContentWrap>
    </Col>
  </Row>
</Section>
```

## What's inside

`src/` is the framework, and exactly what ships to npm. `site/` is the style
guide, and imports the framework as `@nocodesupplyco/mast-astro` just like your project
would.

```
src/                     The framework (the npm package)
├── index.ts             Named exports for every component + BaseLayout
├── styles/              The framework CSS, in cascade layers
│   ├── global.css       Layer order + imports (tokens → base → layout →
│   │                    typography → components → utilities)
│   ├── tokens.css       The theme: every editable value up top, generated
│   │                    fluid clamp() formulas quarantined at the bottom
│   ├── base.css         Reset, semantic element styles
│   ├── layout.css       Section / container / row / col grid, content wrap
│   ├── typography.css   Eyebrow, paragraph sizes, rich text
│   ├── components.css   Buttons, cards, forms, nav, footer, accordion,
│   │                    modal, tabs, slider, marquee, video, tables, icons
│   └── utilities.css    u-* utilities (last layer, so they always win)
├── scripts/             Self-initializing vanilla-TS behaviors; each one
│                        ships only on pages that use its component
├── components/          Typed .astro components (recipes/ = dial-driven
│                        section recipes)
├── dials.ts             The dials: the expression layer above the tokens
└── layouts/             BaseLayout (page shell, head, theme bootstrapping)

bin/mast-astro.mjs       `npx @nocodesupplyco/mast-astro init`: theme.css + agent skill

site/                    The Mast style guide, built with the framework
├── pages/               Cover, styles, components, layouts, blog, 401/404
├── layouts/             SiteLayout: BaseLayout + this site's name, fonts,
│                        favicons (the wrapper a real project writes too)
├── components/          Site chrome: logo, demo nav/footer, style-guide nav
├── styles/              site.css (fonts + theme overrides) and
│                        styleguide.css (styles__* doc chrome)
├── content/             The blog content collection (one .md per post)
├── content.config.ts    Collection schema — bad frontmatter fails the build
├── tuner/               The dev-only /tuner (never ships)
├── training/            Training pages and comments for the tuner
├── lib/                 blog.ts: srcset/sizes/date helpers for post images
└── consts.ts            Site title, description, framework version
```

## Dials and the tuner

Run `npm run dev` and open **`/tuner`**: a zoomable canvas of full pages
beside a panel styled by the tokens it edits. It works in three phases.

1. **Details**: colors, fonts and weights, buttons (radius, colors,
   hover, focus ring), inputs, cards, and icon weight, on a base styles
   page. Save writes the changed lines of `src/styles/tokens.css`.
2. **Expression**: the **dials** in `src/dials.ts` (softness, density,
   type contrast and size, heading and body levels, alignment,
   composition, whitespace), each declared with words for what its ends
   mean. Set them by hand, hand an agent a brief like "serious,
   editorial, lots of air", or tune by eye on the example pages.
3. **Training**: an agent generates pages from the section recipes, you
   comment on their sections, and the agent distills the comments into
   the `mast-design` skill, so any later "build me a page about…" comes
   out in the project's own taste.

The panel keeps to quick, visual choices; anything richer is code, for
you or your agent. The tuner is dev-only and never ships. Details are in
[docs/dials.md](docs/dials.md).

## Theming

`src/styles/tokens.css` defines the theme (in your project, `init` copies
its editable half into `theme.css`). The five `--theme-*` properties resolve through native [`light-dark()`](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/light-dark), so both modes are defined in one place:

```css
--theme-background: light-dark(var(--color-white), var(--color-black));
```

- The saved mode is applied to `<html>` before first paint (no flash), and the OS preference is tracked live until the visitor picks a mode.
- `.u-mode-light` / `.u-mode-dark` force a scheme on any subtree.
- `<Section theme="alt">` swaps in the offset background per section.
- `<ThemeToggle />` renders the switch; the preference persists in localStorage.

Fluid sizes (the type scale, section and card padding) are min/max pairs in rem — the value at a 320px viewport and at 1440px. Adjust the pairs; the interpolation formulas at the bottom of the file are generated and never hand-edited.

## Performance

- **Zero framework JavaScript by default.** Interactive components carry their own script imports; Astro dedupes them per page, so a page ships only the behaviors it renders.
- **Zero runtime dependencies.** The slider is a ~7KB dependency-free engine: native scroll + CSS scroll snap does the movement (touch, momentum — it even works without JavaScript), and a small script adds arrows, pagination, autoplay, loop, fade, keyboard support, and carousel ARIA.
- **No icon font.** `<Icon name="arrow-right" />` inlines the Phosphor SVG at build time.
- **Native platform features** wherever they exist: `<details>` accordions, `<dialog>` modals, `light-dark()` theming, rem-based media queries (breakpoints track the visitor's default font size, so layouts stack for large-font users with no JS), IntersectionObserver scroll animations that respect `prefers-reduced-motion`.
- Link prefetching is enabled for instant-feeling navigation.

## Content collections (the CMS)

Where the Webflow edition used CMS collections, this edition uses [Astro content collections](https://docs.astro.build/en/guides/content-collections/): one Markdown file per entry, stored in the repo — no database.

```
site/content/blog/the-steady-center.md   ← frontmatter + body = one post
site/content.config.ts                   ← schema; bad frontmatter fails the build
site/pages/blog/[slug].astro             ← one template renders every post
```

Query anywhere with `getCollection("blog")` — the components page feeds posts straight into a `<Slider>`, and each detail page renders its Markdown body inside `.rich-text`. Content is versioned in git, edited in any editor, and type-checked like code; swapping in a headless CMS later is just a different loader in `content.config.ts`, with no page changes.

## Pages

- `/` — style guide cover
- `/styles` — typography, color, utilities, layout reference
- `/components` — every component demo
- `/basic-layouts` and `/inspired-layouts` — layout patterns
- `/blog/[slug]` — post template driven by the blog content collection
- `/401`, `/404` — utility pages

## Relationship to Mast for Webflow

This edition is a ground-up rebuild, not a wrapper: no Webflow runtime, no jQuery, no GSAP. The interactive behaviors deliberately keep the same `data-*` attribute APIs as the upstream [Mast scripts](https://github.com/nocodesupplyco/mast), so knowledge transfers both ways.

Migrating an existing Mast for Webflow site? The repo ships a `mast-migrate` skill (`.agents/skills/mast-migrate/`) that walks an export through stripping the Webflow layer, translating markup to this component API, and converting CMS collections into Astro content collections.

## Documentation

- **[Getting started](docs/getting-started.md)** — install, `init`, your
  theme, and updating.
- **[Building with Mast](docs/building-with-mast.md)** — the mindset, class
  types, naming, and how to extend the framework. Start here.
- **[Class reference](docs/class-reference.md)** — every grid, layout, and
  utility class.
- **[Theming](docs/theming.md)** — tokens, fluid pairs, and `light-dark()`.

## Contributing

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for setup instructions and guidelines. To report a security issue, see [SECURITY.md](SECURITY.md).

## Credits

- **Mast Framework** by [No-Code Supply Co.](https://nocodesupply.co/mast)
- **Icons** — [Phosphor Icons](https://phosphoricons.com) (MIT)
- **Typeface** — [General Sans](https://www.fontshare.com/fonts/general-sans) by Indian Type Foundry, via Fontshare
- **Demo photography** — [Unsplash](https://unsplash.com)
- Built with [Astro](https://astro.build)

## License

This project is open source under the [MIT License](LICENSE).
