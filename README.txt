WAAD DESIGN STUDIO — HOLDING PAGE
=================================
Build date: 11 December 2026   (css ?v=8, js ?v=7)

WHAT THIS IS
------------
A static "coming soon" page for waaddesignstudio.com. No build step, no
dependencies, no server-side code. Upload the whole folder as-is.


HOW TO DEPLOY (GitHub Pages — current host)
-------------------------------------------
The live site is served by GitHub Pages from this repository's `main`
branch, `docs/` folder (custom domain in docs/CNAME). Pushing to `main`
publishes; there is no build step. The email-signature images in
docs/email-signature/ are served from the same site, so never delete
that folder.

(The site was first hosted on Netlify, project "cosmic-moxie-e26838",
by dropping a zip on its Deploys tab. That is no longer the live host.)


DNS (lives at GoDaddy)
----------------------
waaddesignstudio.com points to GitHub Pages (confirmed 11 Dec 2026: the
site answers with "server: GitHub.com"). The old Netlify records
(A @ 75.2.60.5, CNAME www -> cosmic-moxie-e26838.netlify.app) are no
longer in use. The domain also carries the Microsoft 365 mail records
(MX, SPF, autodiscover, DKIM) since the Dec 2026 email move; leave those
alone when changing web records.


FILE LAYOUT
-----------
  index.html          every slide, both layouts, the studio section,
                      the contact popup, and the SEO tags + JSON-LD
  robots.txt          allows all crawlers; points to the sitemap
  sitemap.xml         one URL (the home page); bump lastmod on edits
  css/style.css       all styling
  js/app.js           carousel engine, lazy-loading, popup
  assets/svg/         logo, monogram, wordmarks, icons (vector)
  assets/img/         photography (.webp) + two raster text strips


HOW THE TWO LAYOUTS WORK
------------------------
There are two complete slide sets in index.html:

  .set--desktop   9 slides at the 1440 x 1024 design
  .set--mobile    9 slides at the 402 x 872 design

A single media query switches between them:

    @media (max-aspect-ratio: 4/5) { ... }

Portrait-ish screens get the mobile set, everything else gets the
desktop set. js/app.js re-binds the carousel (adopt()) whenever the
breakpoint changes, so rotating a phone does the right thing.

SCALING — PLEASE READ BEFORE EDITING CSS
Sizes are NOT in px. The mobile block sets

    font-size: min(0.248756vw, 0.114679vh)

so that 1em == 1 point of the 402-wide design. Every mobile measurement
is therefore written in em and scales automatically.

Do NOT reintroduce `calc(N * var(--u))` with a `min()` custom property.
iOS Safari fails to resolve it and the page renders completely unstyled.
The em approach exists specifically to avoid that bug. `<button>` needs
`font: inherit` or it will not inherit the scale.


CAROUSEL BEHAVIOUR
------------------
  - auto-advance: 6s normally, 9s if the visitor has "reduce motion" on
  - arrows (desktop only) and swipe both work
  - with "reduce motion" the slides still advance; only the scrolling
    text holds still


CONTACT DETAILS (in index.html, in the popup)
---------------------------------------------
  email      info@waaddesignstudio.com
  instagram  https://www.instagram.com/waaddesignstudio/
  phone      +971 55 300 0242 (also WhatsApp)
  address    Office 402, Emirates Sports Hotel, Dubai Sports City, Dubai
             (south building of the complex; Google pin 25.0372666, 55.2261229)
  hours      Monday to Friday, 9:00-18:00

These must stay identical to the Google Business Profile. If any of them
change, update the studio section, the popup AND the JSON-LD in <head>.


EDITING NOTES
-------------
* Photos are supplied in four sizes each: 1440 / 2400 landscape and
  800 / 1200 portrait. The <picture> element picks the portrait variant
  at the mobile breakpoint. If you swap a photo, replace all four.
* Two pieces of text are images, not fonts: assets/img/marquee-unit.png
  (the scrolling "WE'RE REMODELLING" strip) and assets/img/reach-us-here.png.
  Their typeface could not be extracted from the source PDFs as a
  webfont, so they are rendered artwork. Editing that copy means
  re-cutting those PNGs.
* SVG artwork is recoloured through CSS masks (background-color:
  currentColor + mask: url(...)), so the theme colour drives it. Do not
  hard-code fills in those SVGs.
* Theme colours, per slide, via data-theme on the section:
      burgundy  bg #4B232B  ink #B38580
      olive     bg #464826  ink #95957B
      teal      bg #05242D  ink #26666B
* After changing css/style.css or js/app.js, bump the ?v= number in
  index.html (css is at 8, js at 7) or returning visitors will keep the
  old file.


SEO NOTES
---------
* The JSON-LD in <head> names the studio three ways: name "WAAD Design
  Studio", legalName "Waad Kansou Design Services LLC" (trade licence),
  alternateName "Double You Interiors" (the former name). Keep all three
  on the ProfessionalService (organisation) block only.
* The WebSite block's alternateName must NOT include the old name: Google
  uses WebSite name/alternateName for the site name shown in results, and
  with "Double You Interiors" listed there it showed the old name (seen
  18 Dec 2026). WebSite alternateName is just "Waad Design Studio".
* The studio section below the carousel is the page's only real text.
  Keep it visible; do not hide it or turn it into images.
* Share image: assets/img/og-living-room.jpg (1200 x 630).
  Square logo for Google: assets/img/logo-512.png.


CHANGE LOG
----------
v8.2 (19 Dec 2026) Address now "Office 402, Emirates Sports Hotel" to match
    the Google Business Profile; JSON-LD gains geo coordinates and hasMap.
v8.1 (18 Dec 2026) WebSite alternateName reduced to "Waad Design Studio"
    so Google stops showing "Double You Interiors" as the site name.
v8  (11 Dec 2026) SEO upgrade. Page now scrolls: the carousel is the
    first screen and a text "studio" section follows (about, services,
    featured in, address/hours, contact). Title, description, canonical,
    robots, Open Graph (absolute image URL) and JSON-LD added. Popup email
    and Instagram moved to info@waaddesignstudio.com / @waaddesignstudio.
    robots.txt and sitemap.xml added. Deploy notes switched to GitHub Pages.
v7  Mobile: the stone ground is gone. The coloured panel now runs edge
    to edge, full-bleed, per the design team's November frames. The
    page background colour follows the panel.
v6  Mobile: CONTACT US raised to just below the oval, and the scrolling
    "WE'RE REMODELLING" strip added near the bottom of the panel.
v5  Fixed the blank/unstyled page on iOS Safari (see SCALING above).
v4  Mobile layout built from the studio's 402 x 872 frames.
v3  Netlify badge removed; HTTPS certificate issued.
v2  Live on waaddesignstudio.com.
v1  Desktop build from the 1440 x 1024 frames.
