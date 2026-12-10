# Legal and copyright review of the five demo sites (10 December 2026)

**This is general information, not legal advice.** It is based on the UK rules and official guidance linked below. The questions marked **Solicitor** need a qualified UK solicitor, ideally one who does IP and data protection for small businesses.

## Summary
The sites themselves now cover everything that can be fixed on the page. The remaining gaps are permissions only other people can give: the business owners, the reviewers, and the two customers who took photos. There is also the public GitHub repo. The biggest risk right now is that **diggers-123/Websites is still public** and holds the businesses' names, logos, photos and reviewers' names. Anyone can download them from there, even though the Vercel sites are locked.

## What changed on the sites (version 16)
| Area | Change |
|---|---|
| Copyright, photos | The two photos taken by customers (Carol's window by Cath, Addyman shopfront by Andrew Laycock) are off the sites and out of the deploy folders. Carol's third circle is now its own logo, and Addyman has a marked photo slot. An unused photo with no recorded source (`carols-groom-1.jpg`) was removed. Originals are in `_v16-legal-before/`. |
| Copyright, reviews | Each reviews section has a CHECK line saying to ask each reviewer's permission before launch. Each review policy now says quotes are used only with permission and removed on request. |
| Google's review rules | The rating now has an "as of 6 December 2026" date next to it, as Google's brand guidance asks. It is always described as "on Google". There are no star graphics next to Google's name, and Google's logo isn't used. |
| Consumer law (CMA, DMCC Act 2024) | Lupins' 4.7 from 194 reviews is mostly about Number Thirteen, the previous business. The page now says so next to the rating, in the reviews section and in the review policy, so the rating doesn't mislead. The other sites already had a selection notice, a link to every review, the review policy and no unearned badges. |
| UK GDPR | Every privacy notice now has a section on the people named in reviews (lawful basis is legitimate interests, and names are removed on request) and a section on the hosting company's server logs. The right to object is now listed. Each notice is dated 10 Dec 2026. |
| Passing off and trademarks | Every page footer now says the name, logo and photos belong to the business and the photographers, and are used only to show the business this sample. This adds to the existing "Demo website, not affiliated" bar, `noindex` and Vercel login protection. |
| Accessibility | axe-core shows 0 issues on all 25 pages at phone and desktop widths, and nothing scrolls sideways. |
| Cookies (PECR) | No cookies, analytics or third-party requests: fonts are self-hosted and maps are only links. No banner is needed. |
| Font licences | All fonts are under the SIL Open Font Licence, with the licence file next to each font. That allows use on commercial client sites. Don't sell the font files on their own. |

## What only the owners can give (needed before any site goes live)
| | JL | Lupins | Carol's | Addyman | G-Force |
|---|---|---|---|---|---|
| Written OK to use the business name, logo and photos | Needed | Needed | Needed | Needed | Needed |
| Reviewer permission for each quote (Google suggests replying to the review to ask) | 8 quotes, 7 reviewers | 7 reviewers | 6 reviewers | 7 reviewers | 8 reviewers + Steve's Nextdoor text |
| Customer photo permission | n/a | n/a | Cath (window), or leave it off | Andrew Laycock (shopfront), or ask Keith and Sue for their own photo | n/a |
| Legal name, business type, address, email, VAT (E-Commerce Regs reg. 6) | Needed | Needed | Confirm Carol's Bonnie Dogs Limited 16531883 and show company details | Needed | Needed |
| Hosting company and log retention, email provider, how long enquiries are kept | Needed | Needed | Needed | Needed | Needed |
| Approve the privacy notice and review policy | Needed | Needed, plus OK on the Number Thirteen wording | Needed | Needed | Needed |
| ICO data protection fee (tier 1 is £52 a year; check the self-assessment for exemptions) | Check | Check | Check | Check | Check |

## For you (the web business), not the sites
1. **Make the GitHub repo private.** Even after that, the files stay in the repo's history and in any copies already taken. When the repo is private, nothing more is needed for the sites, because Vercel keeps serving them.
2. **Pitch emails (PECR):** unsolicited marketing emails to sole traders and partnerships need their prior consent. That probably covers JL, Addyman and G-Force, and Lupins until its legal form is known. Limited companies (Carol's appears to be one) can be emailed if you identify yourself and give an easy opt-out. Letters, visits and showing the demo in person aren't restricted in the same way. Check the TPS and CTPS before cold calling. I've passed this to the pitch thread.
3. **Say who made each demo.** Once your business has a name, add it to the demo bar ("Sample made by …"), so it's clear the site isn't the business's own.
4. **Domains:** don't register domains in a client's business name before they agree. Register them in the client's name, or transfer them at launch.
5. **When you host client sites,** you'll process their customers' enquiries for them. That needs a written data processing agreement (UK GDPR Article 28) in your client contract. Your business may also need its own ICO fee.

## Questions for a solicitor
- **Solicitor:** is it lawful to build and show an unsolicited spec site that uses a real business's name, logo, photos and reviews (passing off, trade marks, copyright)? Does keeping it private, login-protected and labelled "not affiliated" make it low risk?
- **Solicitor:** does the business owner's consent cover quoting Google reviews on the business's own site, or is the reviewer's consent needed every time? Google's guidance says reviewer consent is needed. The quotation exception (CDPA s.30(1ZA)) may cover short, credited quotes, but its use for marketing is untested.
- **Solicitor:** client contract terms. Who owns the site, copy and design; a licence for photos the client supplies; liability caps; a care-plan cancellation clause under the Consumer Contracts Regulations if any client is a consumer; and the Article 28 processing terms.
- **Solicitor (optional):** a check of the privacy notice and review policy templates before reusing them for paying clients.

## Sources
- Google, using customer reviews in marketing: [partnermarketinghub.withgoogle.com](https://partnermarketinghub.withgoogle.com/brands/google/use-cases/customer-reviews/). Reviews belong to their authors, consent is needed, describe ratings "on Google" with an "as of" date, and no stars next to Google's name.
- Quotation exception: [CDPA 1988 s.30](https://www.legislation.gov.uk/ukpga/1988/48/section/30)
- ICO fee: [ico.org.uk/fee-guide](https://ico.org.uk/fee-guide) (tier 1 £52, tier 2 £78, tier 3 £3,763)
- CMA short guide on publishing reviews: [gov.uk](https://www.gov.uk/government/publications/fake-reviews-cma208/short-guide-for-businesses-publishing-consumer-reviews-and-complying-with-consumer-protection-law)
- E-Commerce Regulations 2002, reg. 6: [legislation.gov.uk](https://www.legislation.gov.uk/uksi/2002/2013/regulation/6/made)
- Earlier legal pass: `LEGAL-AND-LAUNCH-CHECKLIST.md`. Photo sources: `PHOTO-SOURCES.md`.
