# UTM Urbanism

This is the UTM Urbanism club website. It doesn't have a database or backend —
it's just a set of pages that link out to the tools we already use (Discord,
Google Forms, social media). It's built with a tool called Astro, but you
don't need to know Astro to make most edits below.

## Preview your changes before publishing

```
npm install       # one-time setup
npm run dev
```

This opens a local preview at `http://localhost:4321` that updates live as
you edit and save files. Check your changes here before asking someone to
publish them.

## The site's pages

- **Home** (`/`) — the intro, our focus areas, and the community callout
  (Discord, Instagram, CCR volunteering).
- **Ongoing** (`/ongoing`) — what's happening right now: active initiatives,
  exec/associate team applications (currently a "coming soon" placeholder),
  and the anonymous "Tattle to the President" feedback form.
- **Our Work** (`/our-work`) — a record of past survey reports and press
  coverage. This is the history/portfolio page — nothing current lives here,
  that's what Ongoing is for.
- **About Us** (`/about`) — our founding story and a "Wins So Far" section
  highlighting concrete things the club has accomplished.

Every page shares the same header (nav bar) and footer (socials + a Linktree
link). The nav bar automatically bolds and underlines whichever page you're
currently on — you don't need to do anything for that to work.

## Where things live

```
src/
  pages/                one file per page (index.astro = Home, about.astro = About Us, etc.)
  components/
    Header.astro         nav bar + logo + "Join Us" button
    Footer.astro          bottom bar + socials + Linktree link
    SocialLinks.astro      the row of social icons used in the footer
    Hero.astro              homepage intro + photo
    FocusAreas.astro        the 3 cards on Home ("Commuter Surveys" etc.)
    Community.astro          the Discord/Instagram/CCR callout on Home
    JoinOurTeam.astro         "Exec & Associate Applications" card on Ongoing
    TattleToPresident.astro    the anonymous feedback card on Ongoing
    OurStory.astro              the founding-story text on About Us
    Wins.astro                   the "Wins So Far" cards on About Us
    Icon.astro                    shared component for all the small icons
  data/
    links.ts               every external link (Discord, Google Forms, socials) — edit links here
    our-work.ts              the lists behind Our Work and Ongoing Initiatives
  assets/                 logo.png and club-photo.png
  styles/global.css       the site's colors and font, defined once
```

## Making common edits

### Change a link (Discord invite, Google Form, social media, etc.)

Open **`src/data/links.ts`**. Every external link the site uses is listed
there with a short comment saying what it's for. Change the text between the
quotes and save — every button using that link updates automatically. All of
these links (Discord, Google Forms, socials, survey reports, press) open in a
new tab, so visitors never lose their place on the site.

### Change wording on a page

Find the page or section you want to change (see "Where things live" above)
and edit the plain text inside the file. Headlines and paragraphs are easy to
spot — they're just sentences sitting between HTML-style tags. You don't need
to touch anything else on the line, just the words.

### Add a survey report, press mention, or initiative

Open **`src/data/our-work.ts`**. It has three lists: `initiatives` (shows on
Ongoing), `reports`, and `press` (both show on Our Work). Copy an existing
entry, paste it into the list, and update the title/link/date. It'll appear
on the site automatically — newest entries usually go at the top.

### Add a "win" to the About Us page

Open **`src/components/Wins.astro`**. Near the top is a list of cards (title,
description, icon, color). Copy an existing entry, paste it in, and update
the text. See "Keeping accent colors consistent" below for which color to
pick.

### Add a new page

Add a new file in `src/pages/`, e.g. `src/pages/events.astro`. The easiest way
is to copy an existing page like `about.astro` and edit its content — the
file name becomes the web address automatically (`events.astro` → `/events`).
Then add it to the `pageLinks` list near the top of
**`src/components/Header.astro`** so it shows up in the nav bar.

### Keeping accent colors consistent

Cards and sections across the site (the Home page cards, the "Wins So Far"
cards, the Ongoing page sections) cycle through the same four brand colors in
the same order: red (`maroon`), then orange, then yellow (`gold`), then blue
(`teal`) — matching the four-color stripe at the very bottom of the footer.
If you add or reorder cards, try to keep that same red → orange → yellow →
blue order top-to-bottom (or left-to-right) so the page still feels
consistent with the rest of the site.

### Update the logo or club photo

Drop a new image into `src/assets/`, replacing `logo.png` or `club-photo.png`
(keep the same file name). No resizing needed — the site handles that.

### Change the site's colors

All the colors are defined once, near the top of `src/styles/global.css`.
Change a color code there and it updates everywhere that color is used.

## Publishing

The site is hosted on GitHub Pages at
`https://hardiknarkhede.github.io/utm-urbanism-station/`. Publishing is
automatic — every time changes land on the `main` branch, a GitHub Action
builds the site and updates the live page for you. You don't need to run any
commands yourself; just get your changes into `main` (ask whoever manages the
repo if you're not sure how) and wait a minute or two.

You can watch a deploy's progress, or manually re-run one, from the
repo's "Actions" tab on GitHub.

## Next steps: adding a custom domain

Right now the site lives at the free GitHub URL above. If we buy a real
domain (e.g. through GoDaddy) later, here's the rough plan:

0. **Before doing anything else, check the CCR volunteer form link
   (`links.ccrVolunteer` in `src/data/links.ts`) is still the right one for
   the current year.** It's a Google Form tied to a specific term/year, and
   it's easy to forget to refresh while focused on the domain move.
1. **Buy the domain.**
2. **Point it at GitHub Pages in the registrar's DNS settings**:
   - Apex domain (e.g. `utmurbanism.ca`): four `A` records pointing to
     GitHub's IPs — `185.199.108.153`, `185.199.109.153`,
     `185.199.110.153`, `185.199.111.153`.
   - `www` subdomain: a `CNAME` record pointing to
     `hardiknarkhede.github.io`.
3. **Add the domain in GitHub**: repo → Settings → Pages → Custom domain.
4. **Code changes needed in this repo** (ask whoever's handling the dev
   work to do this part):
   - Add a `public/CNAME` file containing just the domain name, so it
     survives every automated deploy instead of getting wiped out.
   - In `astro.config.mjs`, change `base` back to `/` (or remove it) and
     update `site` to the new domain — the site currently lives at a
     sub-path (`/utm-urbanism-station/`) which a custom domain won't need.
   - Double-check the nav bar, homepage button, and favicon links still
     point to the right place after that change (they're written to
     automatically follow whatever `base` is set to, but worth a look).
5. **Wait for DNS to propagate and GitHub to issue an HTTPS certificate.**
   Usually live within an hour or two; can occasionally take up to 24
   hours. Then turn on "Enforce HTTPS" in the Pages settings.

Total hands-on effort is small (~20–30 minutes across buying the domain,
DNS, and the code change) — most of the time is just waiting.
