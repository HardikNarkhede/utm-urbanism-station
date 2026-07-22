# UTM Urbanism

The UTM Urbanism club website — a mostly single-page site that acts as a
"gateway" to the club's Discord, Google Forms (commuter survey, membership,
feedback, etc.), merch drops, and social media, plus a second page
(`/our-work`) for past survey reports and press coverage.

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
  pages/
    index.astro             # the homepage — imports and orders all the sections below
    our-work.astro           # "/our-work" page: survey reports, press coverage, initiatives
  layouts/Layout.astro     # shared <head>: page title, favicon, font
  components/
    Header.astro           # top nav bar + logo + "Join Us" button
    Hero.astro              # big intro headline + club photo
    OurStory.astro          # "Our Story" text section
    FocusAreas.astro        # the 3 cards (Commuter Surveys / Direct Advocacy / Sustainable Design)
    CommunityMerch.astro    # Discord callout + merch pre-order card
    ResourceHub.astro       # the list of links to Google Forms etc.
    Footer.astro            # bottom bar + social links + Linktree mention
    SocialLinks.astro        # Instagram/Discord/X/TikTok/LinkedIn icon row, used in the footer
    Icon.astro              # small shared component for inline icons
  data/
    links.ts                # every external URL (Discord, forms, merch, socials) in one place
    our-work.ts               # list of past survey reports / press mentions / initiatives
  assets/
    logo.png                 # club logo (used in header, footer, and favicon)
    club-photo.png            # hero photo
  styles/
    global.css                # color palette and font, defined once for the whole site
```

Each section of the homepage is its own component file, and `index.astro` just
lists them in order. To reorder sections, change the order of `<Component />`
tags in `src/pages/index.astro`. To remove a section, delete its line there.

Note that `Header.astro`'s nav links use `/#section-id` (not just `#section-id`)
so they still work when you're on a page other than the homepage, like
`/our-work`. If you add anchors to other sections, follow the same pattern.

## Contributing changes

You don't need to understand Astro deeply to make most common changes below —
find the file, edit the text/values, save, and check `npm run dev`.

### Updating a link (Google Form, Discord, merch store, etc.)

All external links live in **`src/data/links.ts`**. This is the only file you
should need to touch to point the site at a real form or invite:

```ts
export const links = {
  discord: "https://discord.gg/...",   // Discord invite link
  joinUs: "https://forms.gle/...",       // header "Join Us" button
  ccrVolunteer: "https://forms.gle/...",  // CCR volunteer sign-up
  merchDrop: "https://forms.gle/...",       // merch pre-order store/form
  commuterSurvey: "https://docs.google.com/forms/...", // commuter survey Google Form
  tattlePresident: "https://docs.google.com/forms/...", // anonymous feedback Google Form
  membership: "https://forms.gle/...",       // official membership Google Form
  serviceInfo: "https://www.mississauga.ca/...", // weekend service info page

  // socials — shown as icons in the footer
  instagram: "https://www.instagram.com/utmurbanism/",
  tiktok: "https://www.tiktok.com/@utmurbanism",
  twitter: "https://x.com/utmurbanism",
  linkedin: "https://ca.linkedin.com/company/utm-urbanism-club",
  linktree: "https://linktr.ee/utmurbanism", // linked subtly in the footer

  desiredPaths: "https://docs.google.com/forms/...", // used on /our-work
};
```

Every value here is a real, live URL already — this is the one file to edit
whenever a form link changes or expires. Update the string and every
button/card/icon that uses that link updates automatically; nothing else
needs editing.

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

### Adding or removing a social media icon

The footer's social icon row is defined in **`src/components/SocialLinks.astro`**
as a list:

```ts
const socials = [
  { label: "Instagram", href: links.instagram, kind: "icon", icon: "instagram" },
  { label: "Discord", href: links.discord, kind: "icon", icon: "discord" },
  { label: "X", href: links.twitter, kind: "text", text: "X" },
  // ...
];
```

Add or remove entries here to change which platforms show up. Platforms with
a proper line-icon in `Icon.astro` (currently Instagram and Discord) use
`kind: "icon"`; others fall back to a simple letter badge (`kind: "text"`) so
we're not hand-drawing brand logos that could render wrong. The small
"See our Linktree" link sits right below the social row directly in
`Footer.astro`, for people who prefer that format.

### Adding a report, press mention, or initiative to /our-work

The `/our-work` page reads from **`src/data/our-work.ts`**, which exports
three lists: `initiatives`, `reports`, and `press`. Add a new entry to the
relevant array (matching the shape of the existing ones — `title`, `href`,
and either `date` or `description`) and it shows up on the page automatically.
The list order is the display order, so put newer entries wherever you'd like
them to appear.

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
