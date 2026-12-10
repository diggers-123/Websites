# Notes: jl-plastering-services-leeds

**Status:** demo/spec site for pitching only. Not published anywhere, business not contacted. Page has a visible "Demo website" banner and `noindex`.
**Template:** Trades (master trade template: tap-to-call, quote form with postcode + job size filter, reviews, areas)
**Files:** `index.html` (single self-contained file, no external requests except links), `preview-mobile.png`, `preview-desktop.png`

## Placeholders (marked PLACEHOLDER / CHECK on the page)
- Hours (Google says "Open 24 hours", not shown)
- Recent-work photos (2 slots)
- Full list of areas covered
- Quote form not connected (needs Web3Forms/Formspree + tracked number per ops.md)
- Privacy notice / cookie banner

## Accuracy notes
Street address withheld on the site (looks residential); shows "Cookridge, Leeds LS16" only. No price, "free quote", insurance or accreditation claims. Not a Checkatrade member (stub listing, 0 reviews) — not mentioned.
Every review on the page is copied word for word from Google (names as displayed; trims marked with …). Ratings and counts as shown on Google, 6 Dec 2026.

## Evidence of no website and sources (checked 6 Dec 2026)
Method: Google Maps listing (website field and "Add website" prompt), Google web search on the business name, directory listings, guessed domains via DNS (dns.google; NXDOMAIN = not registered), Companies House name search. Facebook/Instagram pages could not be opened directly (403 from Meta without login); their existence comes from Google results. Yell pages were behind a bot check and were not read.

# JL Plastering Services (Jakub) — checked 6 Dec 2026
Google Maps: 5.0 (38 reviews), Plasterer, 24 Dale Park Cl, Cookridge, Leeds LS16 7PR (appears residential — site shows "Cookridge, Leeds" only), 07834 996664, plus code V93F+XV. Hours shown: Open 24 hours (not used on site; placeholder).
Website: none; "Add website" prompt. Owner post on Google 13 Nov 2026: "Another media wall completed for a local customer in Cookridge! ... JL Plastering Services – Quality finishes, every time."
Google search "JL Plastering Services" Leeds: Facebook facebook.com/p/JL-Plastering-Services-61577772726005/ (90+ followers; snippet: "Hi everyone! I'm Jakub from JL Plastering Services, covering Leeds and surrounding areas. Skimming & re-skimming 🛠️ Dry lining Patch rep..."), MyBuilder profile (5/5, 6 reviews, Leeds, no website link), Yell listing (LS16; blocked by bot check, not read), Checkatrade listing (0 reviews), FB community group posts (Adel, Horsforth). No own website. "JL Finishing Ltd" (Companies House 14280681, @jl_finishing_ltd) is an unrelated Cambridgeshire firm.
MyBuilder description (owner-written): "I’m dedicated and reliable plasterer, I’ve worked on a variety of projects, from patch repairs to full room skims, always aiming for a smooth, high-quality finish. I take pride in being punctual, tidy and focused on customer satisfaction."
Services evidenced: skimming/re-skimming walls & ceilings, plasterboarding/overboarding, ceiling repairs after leaks, crack & patch repairs, bonding, dry lining, boarding over fireplaces, plastering over socket chases, media walls, garden office.
Areas evidenced: Cookridge, Adel, Horsforth, "Leeds and surrounding areas".
Quotes (Google, verbatim):
- Rachel O'Hagan (5★, a week ago): "He is friendly, extremely professional, respecful and tidy and his plastering finish is just perfect...."
- Carol Oneill (5★, 3 weeks ago): "Jakub recently re-boarded and plastered our lounge and I can't recommend him highly enough." / "The end finish was superb and required absolutely no further attention when decorating."
- Robert Elliott (5★, a month ago): "He took his shoes off before he walked into our house. Says a lot about someone." / "His timekeeping is unbelievable! So refreshing."
- Matthew Ker Watson (5★, a month ago): "He's honest and his attention to detail reflects in the finished product, my walls are glass smooth."
- RICHARD M (5★, a month ago): "Really good plaster. Very tidy and plaster is like glass.  Job was our media wall with complicated recesses and shelves. Very happy and highly recommended."
- Aishah Bennett (5★, 4 months ago): "We had a crack in the ceiling from a bathroom leak.  Jakub came over within a week and plastered the whole ceiling.  He did an amazing job."
- Diego2k6 (5★, 5 months ago): "He was friendly, turned up when he said he would, worked efficiently, and left everything clean and tidy afterwards."
DNS: jlplasteringservices.co.uk/.com, jlplasteringleeds.co.uk, jlplasteringservicesleeds.co.uk = NXDOMAIN. jlplastering.co.uk = unrelated North Wales firm.
Companies House: no matching Leeds company (only dissolved/unrelated JL plastering companies) — consistent with sole trader.


## Version 2 (6 Dec 2026)
Rebuilt with its own look: plaster-pink and charcoal, Barlow Condensed type, review quote as the headline. Follows the master trade template and the Lead Site offer in the founder plan: tap-to-call bar, quote form with postcode and the job size filter (patch / wall / room / two rooms+), reviews, areas. Headline quote is an excerpt of Matthew Ker Watson's review ("...finished product, my walls are glass smooth."), with the first letter capitalised. Removed v1 lines that were not evidenced (dust sheets, site visit before pricing). Old version: ../_v1/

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
