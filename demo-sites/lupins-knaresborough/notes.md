# Notes: lupins-knaresborough

**Status:** demo/spec site for pitching only. Not published anywhere, business not contacted. Page has a visible "Demo website" banner and `noindex`.
**Template:** Hospitality (menu highlights, dietary tags, opening hours, directions, reviews)
**Files:** `index.html` (single self-contained file, no external requests except links), `preview-mobile.png`, `preview-desktop.png`

## Placeholders (marked PLACEHOLDER / CHECK on the page)
- Full menu and prices
- Photos (2 slots)
- Opening hours to confirm, incl. Christmas

## Accuracy notes
Only reviews written since the rename are quoted (older ones are about Number Thirteen, the previous business). Menu cards use only items mentioned in recent reviews or generic categories. "Delivery" (on Google) and "women-owned" attribute not used — unconfirmed.
Every review on the page is copied word for word from Google (names as displayed; trims marked with …). Ratings and counts as shown on Google, 6 Dec 2026.

## Evidence of no website and sources (checked 6 Dec 2026)
Method: Google Maps listing (website field and "Add website" prompt), Google web search on the business name, directory listings, guessed domains via DNS (dns.google; NXDOMAIN = not registered), Companies House name search. Facebook/Instagram pages could not be opened directly (403 from Meta without login); their existence comes from Google results. Yell pages were behind a bot check and were not read.

# Lupins Coffee & Cake House — checked 6 Dec 2026 (Sunday)
Google Maps: 4.7 (194 reviews), Cafe, £1–10, 13 Castlegate, Knaresborough HG5 8AR, 01423 863058, plus code 2G4M+X4
Options: Dine-in, Takeaway, Delivery. Attributes listed: LGBTQ+ friendly, Identifies as women-owned (not used).
Hours (Google): Mon–Fri 8:30–16:00, Sat 9:00–16:00, Sun closed
Website field: none; panel shows "Add website" prompt.
Popular menu tags on Google: Coffee, Cake. Review summary themes: gluten-free, dairy-free, vegan options; dog-friendly.
Previously "Number Thirteen" (owner Sarah Ward); new owner "Chris" — Your Harrogate article (yourharrogate.co.uk/local-news/harrogate/new-owner-and-name-change-for-knaresborough-coffee-shop/); Harrogate Advertiser also covered.
Google search "Lupins" Knaresborough cafe: results = TripAdvisor, Facebook (facebook.com/lupinsknaresborough), Instagram (@lupinsknaresborough), news, mapquest, findmeglutenfree. No own site.
FB/IG: blocked (HTTP 403) from browser; existence from Google results only.
DNS (dns.google, 6 Dec): lupinsknaresborough.co.uk/.com, lupinscoffee.co.uk, lupinscafe.co.uk, lupinscoffeeandcake.co.uk, lupinscoffeehouse.co.uk/.com all NXDOMAIN. lupins.co.uk = unrelated lupin seed/flour seller.
Post-rename reviews (Google, verbatim):
- Gavin Percy (5★, a month ago): "Now called Lupins under new owners. Was great. Fantastic cakes, great coffee, pleasant, attentive service."
- David Quinn (5★, a month ago): "A great hidden gem delicious coffee and a great selection of bakes with something for everyone, chris and the team are always welcoming. this will be my go too whenever im in Knaresborough"
- Kat T (5★, a month ago): "Their dark chocolate, sea salt and honey hot chocolate is genuinely the best hot chocolate I’ve ever tasted. Great range of dairy free, vegan and gluten free cakes which are all delicious!"
- Simon Dean (5★, a month ago): "Very nice coffee, I cute little small cafe / Gluten-free food and dog friendly, what is not to like"
- Michelle Newton (5★, a month ago): "Lovely retro little cafe with a nice atmosphere, nice cinnamon toast and latte .Friendly owner"
- rosie (5★, a week ago): "Lovely small place, good selection of cakes and pastries!"
- Missmolly (5★, 5 days ago): "Great coffee and fruit scone! Glad I called in 😊"
Companies House: no "Lupins" company matching Knaresborough cafe found (LUPINS (MIDDLESBROUGH) LTD 17301026, Harrogate reg. address, inc. 25 Jun 2026 — relationship unknown, not used).


## Version 2 (6 Dec 2026)
Rebuilt with its own look: cream, lupin purple and mustard, Fraunces serif, chalkboard menu. Hospitality template: open-now badge worked out from the Google hours, menu highlights taken only from reviews (no prices), dietary and dog-friendly tags, Number Thirteen to Lupins story, hours and directions. Old version: ../_v1/

## Version 4 (7 Dec 2026)
Design pass: own layout, one type scale, two weights, one corner radius, no floating badges or clip-art. Same verified content as v3 (kept in ../_v3/). CHECK: match colours and lettering to the real shopfront/van/logo before launch.

## Version 5 (8 Dec 2026)
UI pass: visible section links in the header (no hidden menu), skip link, descriptive link labels, form errors shown by each field plus an error summary (GOV.UK and Baymard pattern), safe-area padding on the mobile call bar. Same content as v4 (kept in ../_v4/).

## Version 6 (8 Dec 2026)
Added privacy.html, review-policy.html, accessibility.html, 404.html, fonts/ (self-hosted, OFL), favicon.svg, apple-touch-icon.png, robots.txt, sitemap.xml, LocalBusiness JSON-LD (no ratings; hours mirror the Google-listed hours, still CHECK), share tags, footer business details. Owner-only items are PLACEHOLDER/CHECK; see ../LEGAL-AND-LAUNCH-CHECKLIST.md.

## Version 7 (8 Dec 2026)
Added real logo/photos from the Google listing and matched brand colours. Sources: ../PHOTO-SOURCES.md. Backup of v6 in ../_v6/.

## Version 8 (10 Dec 2026)
Design pass on the home page (see ../README.md, Version 8). Same verified content as v7, kept in ../_v7/.

## Version 9 (10 Dec 2026)
Photo captions removed (alt text kept). Backup of v8 in ../_v8/.

## Version 10 (10 Dec 2026)
Social links added to the footer (see ../README.md, Version 10).

## Version 11 (10 Dec 2026)
Antislop pass (see ../README.md, Version 11). Backup of v10 in ../_v10/.

## Version 13 (10 Dec 2026)
Figma round (see ../README.md, Version 13). Backup in ../_v12/.

## Version 14 (10 Dec 2026)
UI/UX Pro Max pass (see ../README.md, Version 14, and design-system.md). Backup in ../_v13/.
