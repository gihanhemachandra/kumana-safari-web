# Kumana Wings and Roars Safari — gokumana.com

Static website for Kumana Wings and Roars Safari, a safari operator running private jeep safaris in Kumana National Park (Yala East), Sri Lanka, from Arugam Bay, Pottuvil and Panama.

Live site: https://gokumana.com

No framework, no build step, no backend. Bookings are enquiries sent to WhatsApp. The primary call and WhatsApp number is +94 71 671 6802; +94 70 170 3228 is shown only as a clearly labelled alternate number.

## Repository map

```text
.
├── index.html                         Homepage
├── half-day-kumana-safari.html        Half-day safari page
├── full-day-kumana-safari.html        Full-day safari page
├── kumana-bird-watching.html          Bird-watching page
├── kumana-safari-cost.html            Safari quote guide page
├── best-time-to-visit-kumana.html     Best-time guide
├── cancellation-policy.html           Cancellation terms
├── terms.html                         Terms of use
├── privacy-policy.html                Privacy policy
├── 404.html                           Not-found page
├── about/index.html                   Redirect to the homepage About section
├── blog/index.html                    Redirect to the best-time guide
├── blog/best-time-to-visit-kumana-national-park/index.html
│                                      Redirect to the best-time guide
├── experiences/index.html             Redirect to the homepage Safaris section
├── assets/
│   ├── css/style.css                  All site styles
│   ├── js/script.js                   Navigation, gallery, FAQ, booking form
│   ├── images/                        Site images (WebP + JPEG/PNG fallback)
│   └── favicon-*.png, apple-touch-icon.png, android-chrome-*.png
├── docs/legacy-hosting/               _headers and .htaccess (see NOTE.txt there)
├── .github/workflows/safe-anything.yml
├── .well-known/security.txt
├── CNAME, robots.txt, sitemap.xml, favicon.ico, site.webmanifest,
│   .nojekyll, .gitignore, README.md
└── b8f2a318850502ab6cfb37afc4a1de9e.txt   Search-engine verification file
```

## Where to edit

- Page copy, quote wording and structured data: the page's own HTML file in the root.
  Keep the visible FAQ, the FAQ structured data and the matching policy page
  consistent when terms change.
- Styles: `assets/css/style.css`. Image URLs inside it are relative to that
  folder, for example `../images/hero.webp`.
- Behaviour: `assets/js/script.js` (navigation, gallery lightbox, FAQ,
  booking-form WhatsApp message, and a `whatsapp_click` analytics event hook).
- Images: `assets/images/`. Keep the WebP file plus its JPEG/PNG fallback,
  keep `srcset` entries in step, and keep the gallery `data-full` attribute
  pointing at the full-size image used by the lightbox. Do not rename image
  files without updating every reference.
- Icons: `assets/` (PNG icons) and `favicon.ico` in the root.

## Public URL rules — why files stay in the root

Public page URLs must not change, for SEO and for links already shared.
That is why the public HTML pages, `404.html` and the redirect folders
(`about/`, `blog/`, `experiences/`) stay exactly where they are. Do not move
or rename them.

These root files are also required where they are:

- `CNAME` — sets the `gokumana.com` custom domain on GitHub Pages.
- `robots.txt` and `sitemap.xml` — crawlers only look for them at the root.
- `favicon.ico` — browsers request it at the root by default.
- `site.webmanifest` — linked from the pages; its icon paths are root-relative
  to `assets/`.
- `.nojekyll` — tells GitHub Pages to serve files as-is, without Jekyll.
- `b8f2a318850502ab6cfb37afc4a1de9e.txt` — search-engine verification file;
  moving it would break verification.
- `.well-known/security.txt` — security contact information at the standard
  well-known path.
- `.github/workflows/safe-anything.yml` — GitHub Actions workflow; GitHub only
  runs workflows from that path.

There is an `llms.txt` at the site root. There is currently no `llms-full.txt` and no service worker. If a service worker is added,
keep it in the root: a service worker
only controls the scope at or below its own path.

Only the stylesheet, the script and the legacy hosting files live in
subfolders, because their URLs are internal references that every page
points to explicitly.

## Deployment

GitHub Pages serves the `main` branch root. Pushing to `main` publishes the
site; allow a minute or two, then check https://gokumana.com. There is no
build step and nothing to install. To preview locally, serve the folder with
any static file server (for example `python3 -m http.server`) so relative
asset paths resolve the same way they do live.

## Legacy hosting files

`docs/legacy-hosting/_headers` (Netlify-style) and
`docs/legacy-hosting/.htaccess` (Apache) are kept for reference only.
GitHub Pages ignores both files, so they have no effect on the live site.
See `docs/legacy-hosting/NOTE.txt` before reusing them on another host.

## How booking works

1. The visitor fills in the booking form on the homepage (date, guests,
   safari type, pickup location, notes).
2. `assets/js/script.js` validates the date and builds a pre-filled message.
3. The message opens in WhatsApp to +94 71 671 6802.
4. The operator confirms gate status, availability and your exact quote in the chat.
   Nothing is confirmed by the website itself.

There is no database, no account system and no online payment.

## Tech

- HTML5, CSS3, vanilla JavaScript (ES6). No dependencies, no `npm install`.
- Fonts: Playfair Display and Outfit, from Google Fonts.
- Images: WebP with JPEG/PNG fallback and responsive `srcset`.
- Hosting: GitHub Pages from `main` (root); domain set in `CNAME`.

## Maintenance notes

- Reviews: the business has its first Google review; the homepage links to
  Google reviews and keeps TripAdvisor as a secondary link. Do not copy
  review text onto the site and do not add aggregate-rating structured data
  unless there is a real, current rating to represent.
- Park status: normal park hours are 6:00 AM to 6:00 PM, subject to gate
  status. Do not claim the park is currently open or closed, and do not
  promise wildlife sightings.
- Exact quotes are given on WhatsApp for private jeep safaris (up to 6 guests) and park entrance fees are
  extra. Keep the homepage, the quote guide and the structured data in step
  when quote wording changes, and update the page's `sitemap.xml` lastmod date.
- Security headers cannot be set on GitHub Pages; the archived files in
  `docs/legacy-hosting/` do not change that.

## Minified assets

Pages load `assets/css/style.min.css` and `assets/js/script.min.js`. The readable source files `assets/css/style.css` and `assets/js/script.js` stay in the repo for editing. Anyone editing a source file must regenerate the matching minified file (for example with clean-css for CSS and terser for JS) before publishing, or the live site will keep serving the old minified copy.
