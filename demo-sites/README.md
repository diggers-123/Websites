# Demo sites: 5 local businesses with no website (6 Dec 2026)

Spec sites for pitching. Nothing is published and no business has been contacted. Each website has its own folder. Inside it, `site/` is the code that Vercel serves, `legal/` lists the site's legal pages and what the owner still has to give, `design/` holds the design system and screenshots, and `photo-sources.md` says where each image came from. The folder's `README.md` explains it. The research notes behind each site are kept out of this repo while it is public.

| Business | Where | Template | Google rating | Website evidence |
|---|---|---|---|---|
| [JL Plastering Services](jl-plastering-services-leeds/README.md) (Jakub) | Cookridge, Leeds | Trades | 5.0 (38) | No site on Maps ("Add website"), none in search, guessed domains unregistered |
| [Lupins Coffee & Cake House](lupins-knaresborough/README.md) | 13 Castlegate, Knaresborough | Hospitality | 4.7 (194) | Same; café renamed from Number Thirteen on 1 Oct 2026 under new owner |
| [Carol's Bonnie Dogs](carols-bonnie-dogs-knaresborough/README.md) | 44 High St, Knaresborough | Appointment-based | 4.6 (56) | Same; bonniedogs.co.uk exists but is a disabled hosting page |
| [K Addyman Butchers](k-addyman-butchers-harrogate/README.md) (Keith & Sue) | 20 Commercial St, Harrogate | Small shop | 5.0 (91) | Same; Google listing is unclaimed |
| [G-Force Security](g-force-security-harrogate/README.md) (Steve) | Harrogate | Professional / B2B | 4.9 (13) | No site on Maps; a directory lists gforcesecurity.co.uk, which is broken (ownership unclear) |

## Rules followed
- Only facts found in public listings. No prices, accreditations, insurance, awards or "free quote" claims.
- Reviews quoted word for word with the reviewer's name as shown on Google.
- Home-looking addresses (JL, G-Force) are not shown; town or postcode area only.
- Anything not confirmed is marked PLACEHOLDER or CHECK on the page.
- Every page has a "Demo website, not affiliated" banner and `noindex`.

## Checked but not used
- T Grimshaw Plumbing (Harrogate): its Checkatrade page now returns 404, so the business may have stopped trading.
- Bramley Plastering & Joinery (Leeds): no site, but several serious 1-star reviews.
- CS Cleaning Services By Charlotte (Leeds): no live site, but another web studio already has a preview site for them online.
- Autoelectron (Harrogate): 5.0 from 135 reviews and no site, but the reviews could not be read to quote.

## Before pitching
Facebook and Instagram "About" sections could not be opened (Meta blocks logged-out access), so a website link there can't be fully ruled out. Take a 30-second look while logged in before contacting anyone.

## Version 2 (6 Dec 2026)
All five rebuilt so each has its own design (colours, fonts, layout, illustration) instead of one shared style, following the five template types and the Lead Site offer in the founder plan. Every quote was re-checked word for word against the research notes. The first versions are kept in `_v1/`.

## Version 3 (7 Dec 2026)
Restyled after the research report `../research/reports/Professional small business site design.md` so the sites look less AI-made: no tracked-caps eyebrow labels, no 01/02/03 numbering, no emoji icons, no coloured or italic accent words in headlines, no card-edge stripes or stat strips. Lupins moved off Fraunces (a known AI-font tell). G-Force rebuilt in a light, plain style instead of navy with neon green. Every site now has a favicon, visible focus outlines, 44px tap targets and reduced-motion support. Each reviews section now says the quotes are a selection and links to all reviews on Google: UK guidance (CMA208) bans promoting only positive reviews. Version 2 is kept in `_v2/`.

## Version 4 (7 Dec 2026)
Design pass after `../research/reports/Design pass to look less AI made.md`. The five sites no longer share one template:
- **JL:** a work-led page with a type-only hero and a large grid of photo frames. Archivo replaces Barlow Condensed, headings are in sentence case, and the wavy panel and floating badge are gone.
- **Lupins:** the hero is a printed menu card, followed by a dark band with hours and directions. The arch, sticker, pill buttons and leftover ✿ and 🐾 symbols are gone, and a mobile Directions/Call bar has been added.
- **Carol's:** a plain page led by photos. Karla replaces Baloo and Nunito. The blob, cartoon dog, floating cards and 3D buttons are gone.
- **Addyman:** the hero is a shop-sign fascia, and the counter is shown as price tickets on white tiles. Zilla Slab replaces Playfair Display, and the awning stays.
- **G-Force:** a letterhead style, with Source Serif headings and a facts column. The clip-art house is gone, and the form is no longer on a dark band.

Each site uses one type scale, two weights and one corner radius. Every quote and number was checked against version 3, and nothing was lost or added. Colours have not yet been matched to the real shopfronts or vans, so check them against Street View or owner photos before launch. Version 3 is kept in `_v3/`.

## Version 5 (8 Dec 2026)
A UI pass based on NN/g, Baymard, GOV.UK Design System and WCAG 2.2 guidance:
- **Navigation:** every site has visible section links in the header (no hidden menu), and they wrap on phones.
- **Accessibility:** a "Skip to content" link.
- **Clearer labels:** "read the reviews", "Get a quote" and "Hours and map".
- **Forms:** the JL, Carol's and G-Force forms check each field when you leave it. Errors appear next to the field in plain words, with a summary at the top on submit, and nothing you typed is cleared.
- **Opening status:** Carol's and Addyman show "Open now" or "Closed right now", worked out from their Google-listed hours.
- **Mobile:** the call bar sits clear of the iPhone home bar.
- **Contrast:** the JL placeholder text was fixed to meet contrast rules.

The content is the same as version 4, with every quote and number checked. Version 4 is kept in `_v4/`.

## Version 6 (8 Dec 2026)
Legal and housekeeping pass. See `LEGAL-AND-LAUNCH-CHECKLIST.md`. Each site now has:
- **Legal pages:** a privacy and cookies page, a review policy, an accessibility statement and a 404 page.
- **Footer:** business details, with placeholders for what only the owner knows.
- **Housekeeping:**
  - self-hosted fonts with their licences
  - LocalBusiness structured data, without star ratings
  - share tags, `favicon.svg` and `apple-touch-icon.png`
  - `robots.txt` (blocking crawlers while in demo) and `sitemap.xml`

Every review quote was checked again, and none changed. Version 5 is kept in `_v5/`.

## Version 7 (8 Dec 2026)
Real logos, photos and brand colours from each business's Google listing. See `PHOTO-SOURCES.md` for where every image came from and what was left out.
- **JL Plastering:** five of Jakub's own work photos in "Recent work".
- **Lupins:** the October 2026 shopfront photo; header and colours now match the teal and gold sign.
- **Carol's Bonnie Dogs:** the real circular logo in the header, black and white colours to match the shop, two groom photos and the window.
- **K Addyman:** the blue "K. ADDYMAN, High Class Butcher" sign as the hero, and the shopfront photo.
- **G-Force Security:** the real logo in the header and a "Steve's work" strip of four install photos.

Version 6 is kept in `_v6/`.

## Version 8 (10 Dec 2026)
A design pass on the home pages, so each site has one memorable thing taken from the business itself. Copy, quotes, numbers and placeholders are unchanged (checked by script against version 7). The legal pages pick up the new colours.
- **JL Plastering:** the colours of a freshly plastered room (dry plaster pink, bead white, trowel steel) instead of cream and terracotta. The hero sets “My walls are glass smooth.” in wide Archivo next to Jakub’s media wall photo, edge to edge.
- **Lupins:** the header is the shop sign: a teal fascia with gold lettering, as on Castlegate. The shopfront photo leads the hero, and the menu card has its own section on a gold background.
- **Carol’s Bonnie Dogs:** black and white like the logo, with the window and two grooms in round crops that echo the round badge. One small pink accent, taken from the grooming lead in the photos.
- **K Addyman:** the page is laid out like the shop from the street: the blue fascia edge to edge with the striped awning under it. Products are on slate boards like the chalkboards outside.
- **G-Force:** the phone number sits on a blue keypad display, based on the Texecom keypad in Steve’s own photo that shows “G Force Security”.

Version 7 is kept in `_v7/`. The private Claude previews were updated to match.

## Version 9 (10 Dec 2026)
- **Photo captions removed** on all five home pages, on request. Alt text is kept. Photo dates and credits are still listed in `PHOTO-SOURCES.md`.
- **Carol's round photos re-cropped** so each dog's face sits near the centre of the circle and its head is fully in frame. The new square files are `images/carols-*-round.jpg`, cut from the originals, and the window crop centres on the round logo.

No quote, rating, phone number or placeholder changed. Version 8 is kept in `_v8/`, and the private previews are updated at the same links.

## Version 10 (10 Dec 2026)
Social media links added to every footer, using only profiles confirmed as the right business through Google results. Meta and Nextdoor pages can't be opened logged out, so each one was confirmed by its name, town and phone number in the search snippet.
- **JL Plastering:** Facebook. The Instagram account that comes up in searches, @jl_finishing_ltd, is a different firm, so it isn't linked.
- **Lupins:** Facebook and Instagram.
- **Carol's Bonnie Dogs:** Facebook and Instagram. An X account, @CarolsBonnieDog, was seen on 6 Dec but didn't appear today, so it isn't linked.
- **K Addyman:** Facebook (kaddyman.butchers). CHECK: a second page, "Keith Addymans Dale Butchers" (facebook.com/p/Keith-Addymans-Dale-Butchers-100066879331611/), shows the same phone number. Ask Keith which one he uses.
- **G-Force:** Nextdoor (nextdoor.co.uk/pages/g-force-security/), where the owner description quoted on the site comes from. It is in the footer, the contact details and the structured data. Steve's LinkedIn is a personal profile and his surname differs between sources, so it isn't linked.

g-forcesecurity.co.uk (with a hyphen), checked on 10 Dec 2026, is not Steve's business. It belongs to "G.Force Security Systems", whose founder is named as Glenn Adcock, and it also covers fire alarms and access control. The footer says © 2013, and an earlier check placed the business in Boston, Lincolnshire. Version 9 is kept in `_v9/`.

## Version 11 (10 Dec 2026)
Antislop pass (all six antislop skills). Backup of v10 in _v10/. Quotes, ratings, numbers and placeholders unchanged (checked against v7 text).
- All sites: middle-dot strings in the demo bar, rating line and footer rewritten as sentences; "Read the reviews" is now a real link; pointer cursor on every control; pressed state on buttons; two-column header links on small phones; leftover version comments removed from the CSS.
- JL: the page now has an h1 ("Plasterer in Cookridge, Leeds").
- Lupins: "Find us" button renamed "Hours and directions". Delivery is no longer stated as fact: marked CHECK, because only Google lists it.
- Carol's and G-Force: form error summary heading fixed (h4 to h3) so heading levels don't skip.
- Addyman: removed the unsupported phrase "known to their customers by name"; the three customer-favourite boards are now bigger than the rest.

## Version 13 (10 Dec 2026): Figma round
Backup of the version before this round (including the other thread's baseline UI pass) in _v12/. Quotes, ratings, numbers and placeholders unchanged (checked against v12 text).
Figma file (private, in your Figma drafts): https://www.figma.com/design/rkyZUwXYurToveR1tZqUN0 . Each site is there as editable layers, desktop and mobile, before and after, with a one-line design note.
- JL: Recent work gallery. Portrait photos run two rows tall, landscape ones stack beside them, so none is cropped to the wrong shape; the note sits under the heading. The quote buttons and nav link now go to the form (id="quote" moved from the section to the form).
- Lupins: the empty photo slot in About is smaller (4:3, max 24rem) and sits beside the story at the top.
- Carol's: hero circles are now an overlapping trio, the groomed dog large, the shop window and a second dog at the corners.
- Addyman: the shop photo in Keith and Sue is shown whole in portrait (awning, chalkboards and dog in view).
- G-Force: Steve's work photos sit in one uncropped row at their own shapes on wide screens.
How the Figma frames were made: the page is measured in headless Chrome and rebuilt as an SVG with live text, then uploaded to Figma (scripts were in /tmp/fig, not kept). Figma shows Archivo's wide headings via its width axis.

## Version 14 (10 Dec 2026): UI/UX Pro Max pass
Backup of v13 in `_v13/`. Facts, quotes, numbers, placeholders, logos and photos unchanged (quote diff checked against v12).
- All sites: buttons darken when pressed instead of moving; 150ms colour transitions; `touch-action:manipulation`; `color-scheme: light`; text wraps under very large text settings (checked at 200% text on a 375px phone, 320px, landscape and 1024px: no sideways scroll, no tap target under 44px); phone links in the header are 44px tall; fields stay clear of the fixed call bar.
- All sites: every colour now lives in `:root` tokens (no raw hex elsewhere). Each site has a `design-system.md` documenting its tokens, fonts, breakpoints and signature element.
- All sites: WebP copies of every photo (about 1.5MB down to 0.8MB), JPEG/PNG kept as fallback via `<picture>`. New 1200x630 link-preview image `images/share-1200x630.jpg`; goes into `og:image` once there is a domain (see the comment in `<head>`).
- Same action, same name: JL "Get a quote" everywhere; Addyman "Hours and directions"; G-Force "Send an enquiry"; Carol's call bar "Call 07512 109295".
- JL: fixed a real bug where the page scrolled sideways on phones narrower than 384px.
- Addyman and G-Force: the fascia name, keypad screen, header and form choices now wrap under large text instead of running off the screen.
- Figma: local variable collection "Site colours (v14)" holds every site's colour tokens (135), with CSS code syntax.
- Skipped: slides (no presentation needed), ui-styling's shadcn/Tailwind parts (plain HTML sites), generate-design-system's suggested palettes (they'd replace the colours matched to each real shopfront), dark mode (brand colours are the look).

## Vercel previews (10 Dec 2026)
Each site is a Vercel project in the Digbyc team with Vercel Authentication on every address (only signed-in team members can view): demo-jl-plastering, demo-lupins, demo-carols-bonnie-dogs, demo-k-addyman, demo-g-force-security (all at <name>.vercel.app). Files live on the `demo-sites` branch of github.com/diggers-123/Websites under `demo-sites/`; each project's root directory is its site folder. Each folder has a vercel.json that sends `X-Robots-Tag: noindex, nofollow`, and a .vercelignore that keeps .md notes off the site. The projects are not Git-connected yet, so a push doesn't redeploy by itself.
Fixed during testing: the privacy, review policy, accessibility and 404 pages still had the v6 design; they are now rebuilt from the current home page's head, header, footer and call bar, with their text unchanged (backup in `_v14-legal-before/`). The 404 page uses links that start with `/`, so it works at any address. Rebuild script: /tmp/ux/rebuild_sub.py (container only), rerun it after changing a home page's header or footer.

## Testing round (10 Dec 2026)
Backup of all pages from before this round: `_v15-before/`. Tested with Lighthouse (mobile), axe-core on every page at iPhone SE, Pixel 7 and desktop, a keyboard tab walk, form edge cases and a link check. Fixed: demo bar and call bar now named landmarks; Lupins logo and G-Force keypad link names match their visible text; the "Demo only" form message is announced to screen readers; smaller 400px WebP copies of the JL and G-Force gallery photos and the G-Force logo for phones; cache headers for fonts and images in each vercel.json. Menu links now scroll smoothly to their section (off when the device asks for reduced motion), which replaces the earlier no-smooth-scroll rule. Commit c2073ce on the demo-sites branch.

## Version 16: legal and copyright pass (10 Dec 2026)
Backup of every page from before this pass: `_v16-legal-before/`. Full write-up, including what only the owners or a solicitor can settle: `LEGAL-REVIEW.md`. Quotes, ratings, phone numbers and placeholders unchanged (checked by script); axe shows 0 issues on all 25 pages at 375px and 1280px.
- **Customer photos removed** (Carol's window, Addyman shopfront); see `PHOTO-SOURCES.md`.
- **Reviews:** each reviews section now gives the "as of" date for the rating and has a CHECK line: ask each reviewer's permission before launch (Google's own guidance says reviews belong to their authors and businesses need consent to reuse them). Review policies now say quotes are used only with permission and removed on request. JL's reviews section now links to its review policy.
- **Lupins:** the 4.7 from 194 reviews is mostly about Number Thirteen under the previous owner, so the hero, reviews section and review policy now say so, and the rating is out of the meta description.
- **Privacy notices:** new sections on people named in reviews (legitimate interests, removal on request) and on hosting server logs (PLACEHOLDER for the host and retention), the right to object listed, dated 10 Dec 2026.
- **Footers:** a line saying the name, logo and photos belong to the business and the photographers and are used only to show the business this sample.

## One folder per website (10 Dec 2026)
The repo now has one folder per site:

```
demo-sites/
  LEGAL-REVIEW.md, LEGAL-AND-LAUNCH-CHECKLIST.md, PHOTO-SOURCES.md   (all five sites)
  <site>/
    README.md          what the site is, its preview link, how to edit it
    site/              the website code that Vercel serves (pages, legal pages, images, fonts, vercel.json)
    legal/README.md    this site's legal pages and the owner's to-do list before launch
    design/            design-system.md and desktop and mobile screenshots
    photo-sources.md   where each logo and photo came from
```

Each Vercel project's root directory is now `demo-sites/<site>/site`. The research notes (`notes.md`) are held back from the repo while it is public, because they include home addresses and unconfirmed surnames that the sites deliberately leave out.
