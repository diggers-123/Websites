# Notes: g-force-security-harrogate

**Status:** demo/spec site for pitching only. Not published anywhere, business not contacted. Page has a visible "Demo website" banner and `noindex`.
**Template:** Professional / B2B (services, homes vs business premises, enquiry form with property type)
**Files:** `index.html` (single self-contained file, no external requests except links), `preview-mobile.png`, `preview-desktop.png`

## Placeholders (marked PLACEHOLDER / CHECK on the page)
- Hours (Google and Nextdoor disagree)
- Accreditations, insurance, monitoring options — none claimed
- Enquiry form not connected

## Accuracy notes
Surname differs between sources (Graves / Grays), so the site says "Steve" only. Street address withheld (residential). A directory lists gforcesecurity.co.uk for this business: that domain is broken (TLS error / HTTP 500 WordPress error titled "G-force Security Services | Management Services"); ownership unclear. Either way there is no working site. Check with Steve before pitching.
Every review on the page is copied word for word from Google (names as displayed; trims marked with …). Ratings and counts as shown on Google, 6 Dec 2026.

## Evidence of no website and sources (checked 6 Dec 2026)
Method: Google Maps listing (website field and "Add website" prompt), Google web search on the business name, directory listings, guessed domains via DNS (dns.google; NXDOMAIN = not registered), Companies House name search. Facebook/Instagram pages could not be opened directly (403 from Meta without login); their existence comes from Google results. Yell pages were behind a bot check and were not read.

# G Force Security (Steve) — checked 6 Dec 2026
Google Maps: "G Force security", 4.9 (13 reviews), Security system installation service, 15 St Nicholas Rd, Harrogate HG2 7PX (residential; site shows "Harrogate" only), 07866 618368, plus code XFRP+MW. Google hours: Mon–Sun 8am–8pm. Nextdoor hours: Mon–Sat 08:00–19:00, Sun closed. CONFLICT → site shows no hours (placeholder).
Website field: none; "Add website" prompt.
Google search "G Force Security" Harrogate: Nextdoor page, Yell listing (blocked by bot check), onyourdoorstep.co.uk, LinkedIn "Steve Graves - G Force Security" (130+ followers), harrogateuk.co.uk directory, Cylex, thesecurityinstaller.co.uk forum post (11 Jan 2011: "G-Force Security Intruder Alarms CCTV Door Entry 24 hour callout Based in Harrogate").
Dead/unrelated domains:
- harrogateuk.co.uk directory lists https://gforcesecurity.co.uk for G-Force. That domain: HTTPS fails (TLS error); HTTP returns 500 "There has been a critical error on this website" with title "G-force Security Services | Management Services – Professionalism Is Part Of Our Goals". Ownership unknown (title suggests a different security-services firm). Either way: not a working site.
- g-forcesecurity.co.uk = "G.Force Security Systems", Boston, Lincs (Glenn Adcock) — unrelated.
- gforcesecurity.com = for sale (HugeDomains).
- gforcesecurityharrogate.co.uk, g-forcesecurityharrogate.co.uk: NXDOMAIN.
Companies House: no matching live company (G FORCE SECURITY LIMITED 04691788 = Salford, dissolved 2024, unrelated).
Owner description (Nextdoor, verbatim): "Welcome to G-Force Security. I am a local independent security specialist based in Harrogate. Some of the services I offer include: Design, installation, preventative and corrective maintenance or repairs to intruder alarm and CCTV systems."
Owner first name: Steve (reviews + LinkedIn). Surname differs between sources (Graves on LinkedIn, "Grays" in one review) → site uses "Steve" only.
Evidence of business clients: review by "Beyond Imagination Emporium" ("business premesis"); Katherine Sands ("alarms and cctv for us at both our house and office").
Quotes (Google, verbatim):
- Charlotte Robinson (5★, 2 weeks ago): "Highly recommend Steve at G Force Security! He was absolutely excellent – incredibly knowledgeable, professional and helpful throughout. Fantastic service from start to finish. Thank you, Steve!"
- Diane Gaskill (5★, a month ago): "His care and attention to the task was first rate and his advice, workmanship and installation of the CCTV system excellant."
- Katherine Sands (5★, 5 years ago): "We have used G Force Security for almost 8 years now and have found Steve to be professional at all times. He has provided alarms and cctv for us at both our house and office and the job is always done to a high standard."
- Beyond Imagination Emporium (5★, 11 months ago): "Absolutely brilliant service! I highly recommend Steve, he has done a fab job for me in by business premesis. Very reasonably priced and he went above and beyond. A+++"
- Jim Garwood (5★, a year ago): "Talked us through updating the system so we could operate it thorough an app which was very useful to know."
- Caroline Hanson (5★, a year ago): "Steve fixed my alarm which kept going off at all hours. Great service and very well priced."
- Anthea Sanders (5★, a year ago): "He’s so thorough and takes such pride in his work and makes sure you are fully versed in the workings of the equipment before he leaves."
- Tracey Thomas (5★, 5 years ago): "Had a problem with our alarm on a Sunday afternoon and Steve was straight out to sort it for us."


## Version 2 (6 Dec 2026)
Rebuilt with its own look: navy and signal green, IBM Plex type, system-status panel. Professional/B2B template: four-stage services (design, install, maintain, repair) from Steve's own Nextdoor description, homes vs business premises with review evidence, enquiry form with property type, system and need. No hours or areas shown (marked CHECK); no accreditations claimed. Old version: ../_v1/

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
Nextdoor link added: https://nextdoor.co.uk/pages/g-force-security/ (Google result: "G Force security - Harrogate, England", snippet matches the owner description). Re-checked g-forcesecurity.co.uk in the browser on 10 Dec: "G.Force Security Systems", founder Glenn Adcock, (c) 2013, so not Steve. LinkedIn (Steve Graves) not linked: personal profile, surname unconfirmed. bizseek.co.uk lists another "G Force Security" at 4 Hawes Road HG1 4SB, 01423 884885; it is not used, and is worth asking Steve about.

## Version 11 (10 Dec 2026)
Antislop pass (see ../README.md, Version 11). Backup of v10 in ../_v10/.

## Version 13 (10 Dec 2026)
Figma round (see ../README.md, Version 13). Backup in ../_v12/.

## Version 14 (10 Dec 2026)
UI/UX Pro Max pass (see ../README.md, Version 14, and design-system.md). Backup in ../_v13/.
