# UTM Urbanism

The UTM Urbanism club website — a single-page site that acts as a "gateway" to
the club's Discord, Google Forms (commuter survey, membership, feedback,
etc.), and merch drops.

Built with [Astro](https://docs.astro.build) + [Tailwind CSS](https://tailwindcss.com).
No backend, no database — everything is static and just links out to
external tools the club already uses.

## Getting started

```
npm install
npm run dev
```

This starts a local dev server (prints a URL, usually `http://localhost:4321`)
that live-reloads as you edit files. Other useful commands:

```
npm run build     # generates the production site into dist/
npm run preview   # serves the built dist/ folder locally, to sanity-check a build
```

## How the site is structured

```
src/
  pages/index.astro       # the homepage — imports and orders all the sections below
  layouts/Layout.astro     # shared <head>: page title, favicon, font
  components/
    Header.astro           # top nav bar + logo + "Join Us" button
    Hero.astro              # big intro headline + club photo
    OurStory.astro          # "Our Story" text section
    FocusAreas.astro        # the 3 cards (Commuter Surveys / Direct Advocacy / Sustainable Design)
    CommunityMerch.astro    # Discord callout + merch pre-order card
    ResourceHub.astro       # the list of links to Google Forms etc.
    Footer.astro            # bottom bar
    Icon.astro              # small shared component for inline icons
  data/
    links.ts                # every external URL (Discord, forms, merch) in one place
  assets/
    logo.png                 # club logo (used in header, footer, and favicon)
    club-photo.png            # hero photo
  styles/
    global.css                # color palette and font, defined once for the whole site
```

Each section of the page is its own component file, and `index.astro` just
lists them in order. To reorder sections, change the order of `<Component />`
tags in `src/pages/index.astro`. To remove a section, delete its line there.

## Contributing changes

You don't need to understand Astro deeply to make most common changes below —
find the file, edit the text/values, save, and check `npm run dev`.

### Updating a link (Google Form, Discord, merch store, etc.)

All external links live in **`src/data/links.ts`**. This is the only file you
should need to touch to point the site at a real form or invite:

```ts
export const links = {
  discord: "#",          // Discord invite link
  joinUs: "#",             // header "Join Us" button
  ccrVolunteer: "#",        // CCR volunteer sign-up
  merchDrop: "#",            // merch pre-order store/form
  commuterSurvey: "#",        // Winter commuter survey Google Form
  tattlePresident: "#",         // anonymous feedback Google Form
  membership: "#",               // official membership Google Form
  serviceInfo: "#",                // 110 weekend service info page
};
```

Replace the `"#"` placeholders with real URLs (in quotes) and every button/card
that uses that link updates automatically — nothing else needs editing.

### Adding, removing, or editing a Resource Hub link

The two-column link cards (currently "Tattle to the President" and "Official
Membership") are defined as a list in **`src/components/ResourceHub.astro`**,
near the top:

```ts
const resources = [
  {
    href: links.tattlePresident,
    icon: "alert-triangle",
    accent: "border-maroon text-maroon",
    title: "Tattle to the President",
    description: "Anonymous feedback on campus transit issues.",
  },
  // add a new resource card by adding another object here
];
```

To add a new card, copy one of these objects, point `href` at a new entry you
add to `links.ts`, and change the `title`/`description`. To remove one, delete
its object. The featured teal banner ("Winter 2026 Commuter Survey") and the
"110 Weekend Service Information" row are written directly further down in the
same file if you need to change their text.

### Editing text/copy

Headlines, paragraphs, and button labels are plain text inside their section's
`.astro` file (e.g. the hero headline is in `Hero.astro`, the focus area
descriptions are in the `areas` list in `FocusAreas.astro`). Search the
component for the words you want to change and edit them directly.

### Updating the club photo or logo

Replace the image files in **`src/assets/`** (`logo.png`, `club-photo.png`)
with a new file of the same name. Astro automatically compresses and resizes
these at build time, so you can drop in a normal full-resolution photo — no
manual resizing needed. If you rename the file, update the `import` line at
the top of `Hero.astro` / `Header.astro` / `Footer.astro` to match.

The favicon (browser tab icon) is generated separately from the logo and
lives in `public/` (`favicon.ico`, `favicon-16.png`, `favicon-32.png`,
`apple-touch-icon.png`). If you get a new logo, regenerate these with an image
tool (e.g. ImageMagick: `magick logo.png -define icon:auto-resize=64,48,32,16 public/favicon.ico`)
rather than editing them by hand.

### Changing colors or fonts

The whole site's color palette is defined once in **`src/styles/global.css`**:

```css
@theme {
  --color-cream: #f3ead6;
  --color-teal: #5c9a94;
  --color-orange: #e2822e;
  --color-maroon: #7d1f3d;
  --color-gold: #e8b923;
  --color-charcoal: #262220;
}
```

Change a hex value here and every component using that color (e.g. `bg-orange`,
`text-maroon`) updates across the whole site. The font is set on the same file
via `--font-sans`.

### Adding a brand-new section or page

New sections: create a new `.astro` file in `src/components/`, then import
and drop it into `src/pages/index.astro` where you want it to appear.

New pages (e.g. a separate `/about` page): add a new file under
`src/pages/`, e.g. `src/pages/about.astro` — Astro turns any file there into
a route automatically. See [Astro's routing guide](https://docs.astro.build/en/guides/routing/)
for details.

## Deploying

`npm run build` outputs a fully static site to `dist/` that can be hosted on
any static host (Vercel, Netlify, GitHub Pages, Cloudflare Pages, etc.) — no
server runtime required.
