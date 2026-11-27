# Fixes applied (branch: fix/performance-and-404)

## 1. Gallery image performance (biggest win)
- The 10 gallery photos (`assets/images/real/*.jpg` + vehicle3) were plain
  `<img>` tags loading 240–595 KB each (~3.7 MB total for the grid).
- Generated WebP + optimized JPEG at 400w / 800w / full, wrapped each in
  `<picture>` with `srcset`/`sizes`, `decoding="async"`, and corrected
  width/height to each photo's real aspect ratio (prevents layout shift —
  two photos are portrait, but were declared 600x420).
- Result: gallery grid now loads ~919 KB on desktop (800w WebP) and
  ~242 KB on mobile (400w WebP) — a 75–93% reduction.
- Lightbox now loads the full-resolution WebP via `data-full` instead of
  the card image.

## 2. Social share image
- OG/Twitter image was hero.png at 932 KB. Replaced with a proper
  1200x630 crop, hero-og.jpg at 148 KB (WebP version also generated).

## 3. Branded 404
- Added 404.html (GitHub Pages serves it automatically) with home +
  WhatsApp booking CTAs, replacing GitHub's generic error page.

## 4. Small code/SEO fixes
- Removed empty `src=""` on the lightbox image (caused a spurious request).
- Removed obsolete `keywords` and ICBM meta tags; shortened <title>.
- Added `.well-known/security.txt`.
- script.js: WhatsApp links now push a `whatsapp_click` event to
  dataLayer / Plausible *if* analytics is added later (no-op until then).

## Still needs owner input (not invented)
- Prices ("from $X") for Half Day / Full Day safaris.
- Real reviews / Google or TripAdvisor rating for social proof.
- An analytics ID (GA4 or Plausible) — tracking hooks are ready.
- Confirm the primary WhatsApp number: +94 71 671 6802 is used in most
  places, +94 70 170 3228 also appears in the contact section.
- GitHub Pages ignores `_headers` and `.htaccess` — those files give a
  false sense of security/caching. Real headers require moving to
  Cloudflare Pages / Netlify, or putting Cloudflare in front.
