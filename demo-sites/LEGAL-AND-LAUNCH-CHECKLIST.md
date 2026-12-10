# Legal and launch checklist for the 5 demo sites (8 Dec 2026)

## What is now built into every site (version 6)
- **Privacy and cookies page:** `privacy.html`. It covers who the controller is, what is collected, the lawful basis, who it is shared with, where it is stored, how long it is kept, people's rights and how to complain to the ICO. It also has a cookies section saying the site uses no cookies or tracking. This follows the ICO's list of what a privacy notice must include ([ICO](https://ico.org.uk/for-organisations/advice-for-small-organisations/how-to-write-a-privacy-notice-and-what-goes-in-it/)).
- **Review policy:** `review-policy.html`. It covers where the reviews come from, that the quotes are a selection, the bans on fake and incentivised reviews, and how to report a review. The CMA requires businesses that publish reviews to have a policy that "clearly prohibits fake reviews" and states their approach to incentivised reviews ([CMA short guide](https://www.gov.uk/government/publications/fake-reviews-cma208/short-guide-for-businesses-publishing-consumer-reviews-and-complying-with-consumer-protection-law)). Each reviews section links to it.
- **Accessibility statement:** `accessibility.html`. Private businesses don't have to publish one (that duty applies to the public sector), but it is good practice and supports the Equality Act duty to make reasonable adjustments.
- **Business details in every footer:** name, geographic address, phone, email and VAT number. The E-Commerce Regulations 2002, reg. 6, require a business website to give its name, geographic address, email, any trade register number and its VAT number if it is VAT-registered ([legislation.gov.uk](https://www.legislation.gov.uk/uksi/2002/2013/regulation/6/made)).
- **Privacy line under every enquiry form,** linking to the notice.
- **Self-hosted fonts:** the font files and their SIL Open Font Licence files are in `fonts/`. Nothing is loaded from Google, so there is no data transfer and no cookie banner is needed.
- **Business data for Google:** LocalBusiness structured data with name, address, phone, social links, and opening hours where they are listed. It deliberately has no star-rating markup, because Google doesn't show stars for reviews of a business on its own site.
- **Share previews:** Open Graph and Twitter tags, a theme colour, `favicon.svg` and `apple-touch-icon.png`.
- **Other pages and files:**
  - a `404.html` page
  - `robots.txt`, which blocks crawlers while the sites are demos
  - `sitemap.xml`, with a placeholder domain

## Only the owners can supply these (marked PLACEHOLDER or CHECK on the pages)
| Item | JL | Lupins | Carol's | Addyman | G-Force |
|---|---|---|---|---|---|
| Legal name and business type (sole trader, partnership or Ltd) | Jakub's full name; sole trader? | Owner name, or company name and number | Confirm it is Carol's Bonnie Dogs Limited (16531883), then show the registered name, "Registered in England and Wales", the number and the registered office | Keith and Sue's legal names; sole trader or partnership | Steve's full name; sole trader? |
| Geographic address (the law requires one; it doesn't have to be a home address) | Needed | Shown | Shown | Shown | Needed |
| Business email | Needed | Needed | Needed | Needed | Needed |
| VAT number (only if VAT-registered) | ? | ? | ? | ? | ? |
| Email and hosting providers, and where data is stored | Needed | Needed | Needed | Needed | Needed |
| How long enquiries are kept | Needed | Needed | Needed | Needed | Needed |
| Confirm no paid or incentivised reviews, and how often reviews are checked | Needed | Needed | Needed | Needed | Needed |
| Opening hours (these feed the Google business data) | n/a | Confirm | Confirm | Confirm (directories disagree) | n/a |

## Photos and logos (added 8 Dec 2026)

- Every logo and photo on the sites came from the business's own Google listing. `PHOTO-SOURCES.md` lists each one, who posted it and when.
- Before launch, get the owner's OK for each photo and ask for the original files, because the site copies are web-size screen captures.
- Two photos were posted by customers: the Addyman shopfront and the Carol's window. They belong to those customers. Ask permission through the owner, or replace them with the owner's own photos.

## Before going live (the owner or us)
1. **ICO data protection fee:** most small businesses that handle customer details electronically must pay it unless they are exempt. Check with the [ICO's fee self-assessment](https://ico.org.uk/for-organisations/data-protection-fee/self-assessment/).
2. **Domain:** set up the real domain, then:
   - add a canonical tag, `og:url` and `og:image`
   - replace `example.com` in `sitemap.xml`
   - switch `robots.txt` to allow crawling
   - remove `noindex` and the demo banner
3. **Forms:** connect them to email, and update the privacy notice with the provider used.
4. **Google Business Profile:** add the website link, and make sure the name, address and phone number match the site exactly.
5. **Owner review:** have the owner read and approve the privacy notice and review policy. They make legal statements in the owner's name.

This is general information, not legal advice.

## Added 10 December 2026 (version 16)
See `LEGAL-REVIEW.md` for the full list. New owner items: written permission from each quoted reviewer, written OK for every photo and logo, the hosting company and log retention for the privacy notice, and (Lupins) Chris's OK on how the Number Thirteen-era rating is described.
