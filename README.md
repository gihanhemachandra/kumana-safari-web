# Kumana Wings & Roars — gokumana.com

Static website for Kumana Wings & Roars, a safari operator running private jeep safaris in Kumana National Park (Yala East), Sri Lanka, from Arugam Bay and Panama.

Live site: https://gokumana.com

No framework, no build step, no backend. Bookings are enquiries sent to WhatsApp.

## Pages

| Page | File | Contents |
| --- | --- | --- |
| Home | `index.html` | Safari packages, gallery, fleet, FAQ, booking form, map |
| Half-day safari | `half-day-kumana-safari.html` | 4–5 hour safari details |
| Full-day safari | `full-day-kumana-safari.html` | 10–12 hour safari details |
| Bird watching | `kumana-bird-watching.html` | Bird-watching safari details |
| Safari cost | `kumana-safari-cost.html` | Per-jeep pricing and what is / is not included |
| Best time to visit | `best-time-to-visit-kumana.html` | Month-by-month guide |
| Cancellation policy | `cancellation-policy.html` | Cancellation and rescheduling terms |
| Terms | `terms.html` | Terms of use |
| Privacy policy | `privacy-policy.html` | Privacy policy |
| 404 | `404.html` | Not-found page |

## How booking works

1. The visitor fills in the booking form on the homepage (date, guests, safari type, pickup location, notes).
2. `script.js` validates the date and builds a pre-filled message.
3. The message opens in WhatsApp to +94 71 671 6802.
4. The operator confirms availability and price in the chat. Nothing is confirmed by the website itself.

There is no database, no account system, and no online payment.

## Tech

- HTML5, CSS3, vanilla JavaScript (ES6). No dependencies, no `npm install`.
- Fonts: Playfair Display and Outfit, from Google Fonts.
- Images: WebP with JPEG fallback, responsive `srcset`, in `assets/images/`.
- Hosting: GitHub Pages, from the `main` branch (root).
- Domain: `gokumana.com`, set in the `CNAME` file.

## Repository structure

```text
index.html          Homepage
style.css           All styles
script.js           Navigation, gallery lightbox, FAQ, booking form
*.html              Landing and legal pages listed above
assets/images/      Site images (WebP + JPEG)
sitemap.xml         9 URLs, matching the pages above except 404
robots.txt          Crawler rules
site.webmanifest    PWA manifest
_headers            Headers/caching config — see Limitations
.htaccess           Apache config — see Limitations
404.html            Not-found page
CNAME               Custom domain
```

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000

## Deploy

Push to `main`. GitHub Pages deploys automatically. Uploading files through the GitHub web interface works the same way.

## Structured data and SEO

`index.html` contains one JSON-LD block with: `TravelAgency`, `TouristDestination` (Kumana National Park), `OfferCatalog` / `TouristTrip` (half-day and full-day safaris), and `FAQPage` matching the visible FAQ.

Each landing page has its own title, meta description, canonical URL, and FAQ schema.

No review rating is claimed anywhere. There are no verified reviews to base one on yet.

## Where to change things

| Change | Where |
| --- | --- |
| Packages and prices | `index.html`, section `#safaris`, and `kumana-safari-cost.html` |
| Booking WhatsApp number | Search `94716716802` in `index.html` and `script.js` |
| Phone / email shown on site | Search in `index.html` |
| Colours and fonts | `:root` variables at the top of `style.css` |
| Gallery photos | `index.html`, section `#gallery`, and `assets/images/` |

## Limitations — read before assuming

- **Security and cache headers are not active on the live site.** `_headers` and `.htaccess` are kept in the repo for other hosts, but GitHub Pages ignores both. The live site is served with GitHub Pages' default headers and `Cache-Control: max-age=600`.
- **No analytics is connected.** `script.js` pushes WhatsApp click events to `dataLayer`, but no GA4 or Tag Manager is loaded, so nothing is recorded.
- **Cancellation policy rates are placeholders.** The fee table in `cancellation-policy.html` still shows placeholder text instead of real rates. It needs real rates, or the table removed.
- **No online confirmation or payment.** All bookings are manual, over WhatsApp.

## Contact

- Operator: Kumana Wings & Roars
- Location: Okanda Gate, Kumana National Park — pickups from Arugam Bay, Panama, and Pottuvil
- Email: bookings@gokumana.com
- WhatsApp: +94 71 671 6802 (booking form), +94 70 170 3228 (also listed on the site)
