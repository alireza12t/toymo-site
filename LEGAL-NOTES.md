# Legal pages: notes

Written 2026-12-07. These notes explain the draft legal pages on this site and the public sources behind them. They are not legal advice. A Quebec lawyer should review the pages before they take effect.

## The pages

| Page | What it covers |
|---|---|
| `terms.html` | Who runs Toymo, what the terms cover, age (18+ to order, paint kits 14+), consent for photos of other people, how we may use photos (only to run Toymo), model files, what to expect from a figure, orders and the details shown before you pay, shipping and late delivery, cancelling and refunds, card disputes, Apple subscriptions, safety, models that break the rules, delays, our responsibility, how the terms can change, Quebec law and your home courts, French first, contact |
| `rules.html` | Scanning people (consent, children, public figures, memorial figures), what we won't print, how we check orders, ages, how to report a problem or ask for a takedown, police and government requests, paint kit safety, figure safety |
| `privacy.html` | The approved "Services we use" text is unchanged. New draft sections: who's responsible, what the app collects, photos of other people, every company that gets information (Meshy, Anthropic, Stripe, Shapeways, Slant 3D, Canada Post, Amazon Web Services, Apple, Google, Telegram), information leaving Quebec, how long we keep each kind of information, your rights and how to ask for deletion, children, keeping it safe, changes |
| `index.html` | Footer links to the three pages, and consent wording under both waitlist forms |

## How to finish the drafts

1. Fill every placeholder in square brackets (listed below).
2. Check that every `[CONFIRM]` line describes how Toymo really works on launch day, or change or remove it. Once the Draft badge comes off, each line is a promise.
3. Add the French versions. Quebec's Charter of the French Language asks for French versions of the site and the terms, and the French terms must be offered first.
4. Have a Quebec lawyer review the terms and rules.
5. Remove `class="draft"` from every block, the `.draft` and `.banner` CSS, the banner paragraph, and the `noindex` line on `terms.html` and `rules.html`. Update the dates.

Placeholders: `[LEGAL NAME]`, `[MAILING ADDRESS]`, `[CONTACT EMAIL]`, `[PHONE]`, `[PRIVACY EMAIL]`, `[NAME]`, `[TITLE]`, `[CANCEL WINDOW]`, `[14]`, `[REPLY DAYS]`, `[FRENCH VERSION LINK]`. The index page placeholders sit in the waitlist consent note.

`[CONFIRM]` marks a line that must be made true before launch:

| Page | Line | What has to happen |
|---|---|---|
| Terms | We email you a copy of your order | The order copy email |
| Privacy | Waitlist consent record and unsubscribe within 10 business days | Keep the record and handle unsubscribes |
| Privacy | We ask for your OK before photos go to Meshy | A consent step in the app before the upload |
| Privacy | Companies use information only for us, under their terms with us | Check each company's data terms |
| Privacy | Assessment before information leaves Quebec | Write the transfer assessment |
| Privacy | Orders kept 6 years | Delete or make anonymous after 6 years |

The keep times on the privacy page (30 days, 90 days, 14 days, a year, 35 days of backups) and the photo handling match the app's code as of 2026-12-07.

## Situations the pages address

| Situation | Where it's handled |
|---|---|
| A figure of someone who didn't agree | Terms "Your photos", Rules "Scanning people" and takedown section, Privacy "Photos of other people" |
| A figure of a child | Rules "Scanning people" (parent or guardian only) |
| Celebrities and public figures | Rules "Scanning people" (only with their written OK) |
| Someone who has passed away | Rules "Scanning people" (removed on the family's request) |
| Characters, artwork, toys and logos owned by others | Rules "What we won't print", takedown section |
| Nudity, sexual content, anything sexualizing a child | Rules "What we won't print" (reported to police and the Canadian Centre for Child Protection) |
| Hate symbols | Rules "What we won't print" |
| Weapons and weapon parts | Rules "What we won't print" |
| Minors using the app | Terms and Rules "Ages", Privacy "Children" |
| Small parts, paint, allergies, splinters | Rules "Paint kit safety" and "Figure safety", Terms "Safety" |
| A figure that doesn't look right | Terms "What to expect from your figure" (legal warranty kept) |
| A paint plan that doesn't work out | Terms "What to expect from your figure" |
| A figure broken or lost in shipping | Terms "Shipping" |
| A late order | Terms "Shipping" and "Cancelling and refunds" |
| Card disputes and chargebacks | Terms "Cancelling and refunds" |
| A data breach | Privacy "Keeping it safe" |
| Police or government requests | Rules "Requests from police and governments" |

## Sources

All read on 2026-12-07. Federal acts were current to 2026-11-12 and Quebec texts to 2026-10-15 on the day.

**Quebec**
- Consumer Protection Act (P-40.1): https://www.legisquebec.gouv.qc.ca/en/document/cs/P-40.1 (s. 10, 11, 11.1, 11.2, 13, 19, 19.1, 22.1, 37, 38, 41, 53, 54.1 to 54.16, 187.28, 187.29, 219, 228, 261, 262, 272, 277, 278)
- Regulation under the CPA (P-40.1, r. 3): https://www.legisquebec.gouv.qc.ca/en/document/cr/P-40.1,%20r.%203
- Quebec government release on prohibited clauses, 2026-09-29: https://www.quebec.ca/nouvelles/actualites/details/prix-superieur-au-prix-annonce-et-stipulations-interdites-complexe-auto-plus-inc-plaide-coupable-72555
- Quebec government release on the 2026 consumer changes, 2026-09-10: https://www.quebec.ca/nouvelles/actualites/details/revente-de-billets-et-abonnements-a-divers-produits-et-services-la-loi-resserree-des-samedi-pour-une-meilleure-protection-des-consommateurs-72420
- Civil Code of Quebec: https://www.legisquebec.gouv.qc.ca/en/document/cs/CCQ-1991 (art. 3, 35, 36, 625, 1435 to 1437, 1468, 1469, 1473, 1474, 1610, 3117, 3149)
- Charter of human rights and freedoms (C-12): https://www.legisquebec.gouv.qc.ca/en/document/cs/C-12 (s. 4, 5, 49)
- Charter of the French language (C-11): https://www.legisquebec.gouv.qc.ca/en/document/cs/C-11 (s. 50.2, 51, 51.1, 52, 52.1, 55, 57, 58, 63, 67, 68, 177, 204.21, 204.26, 205) and its regulation (C-11, r. 9): https://www.legisquebec.gouv.qc.ca/en/document/cr/C-11,%20r.%209
- OQLF, contracts of adhesion: https://www.oqlf.gouv.qc.ca/francisation/entreprises/contrats-adhesion.html
- OQLF, trademarks on products: https://www.oqlf.gouv.qc.ca/francisation/entreprises/marque-commerce-produits.html
- OQLF, website fine, 2026-05-15: https://www.oqlf.gouv.qc.ca/office/communiques/2026/20260515_infraction_comac_corporation.aspx
- Act respecting the protection of personal information in the private sector (P-39.1, Law 25): https://www.legisquebec.gouv.qc.ca/en/document/cs/P-39.1 (s. 3.1 to 3.8, 4.1, 6, 8, 8.1, 8.2, 9.1, 12 to 15, 17, 18.3, 23, 27, 28, 28.1, 90.12, 91, 93.1)
- Regulation on confidentiality incidents (A-2.1, r. 3.1): https://www.legisquebec.gouv.qc.ca/en/document/cr/A-2.1,%20r.%203.1
- Act to establish a legal framework for information technology (C-1.1): https://www.legisquebec.gouv.qc.ca/en/document/cs/C-1.1 (s. 44, 45)
- CAI, biometrics: https://www.cai.gouv.qc.ca/protection-renseignements-personnels/sujets-et-domaines-dinteret/biometrie and guide https://www.cai.gouv.qc.ca/uploads/pdfs/CAI_GU_Biometrie_Organisations.pdf
- Act respecting the legal publicity of enterprises (P-44.1): https://www.legisquebec.gouv.qc.ca/en/document/cs/P-44.1 (s. 21)

**Canada**
- PIPEDA: https://laws-lois.justice.gc.ca/eng/acts/P-8.6/FullText.html and Breach of Security Safeguards Regulations: https://laws-lois.justice.gc.ca/eng/regulations/SOR-2018-64/FullText.html
- OPC: PIPEDA in brief https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/pipeda_brief/ ; meaningful consent https://www.priv.gc.ca/en/privacy-topics/collecting-personal-information/consent/gl_omc_201805/ ; cross-border processing https://www.priv.gc.ca/en/privacy-topics/airports-and-borders/gl_dab_090127/ ; biometrics https://www.priv.gc.ca/en/privacy-topics/health-genetic-and-other-body-information/biometrics/gd_bio_org-final/ ; breaches https://www.priv.gc.ca/en/privacy-topics/business-privacy/breaches-and-safeguards/privacy-breaches-at-your-business/gd_pb_201810/
- Bill C-36 status: https://www.parl.ca/legisinfo/en/bill/45-1/c-36
- Canada's Anti-Spam Legislation: https://laws-lois.justice.gc.ca/eng/acts/E-1.6/FullText.html (s. 6, 10, 11, 13, 20) and Electronic Commerce Protection Regulations: https://laws-lois.justice.gc.ca/eng/regulations/SOR-2012-36/FullText.html (s. 2 to 4); ISED guidance: https://ised-isde.canada.ca/site/canada-anti-spam-legislation/en/node/7
- Competition Act: https://laws-lois.justice.gc.ca/eng/acts/C-34/FullText.html (s. 52, 74.01); Competition Bureau, Made in Canada claims: https://competition-bureau.canada.ca/en/deceptive-marketing-practices/made-canada-claims
- Canada Consumer Product Safety Act: https://laws-lois.justice.gc.ca/eng/acts/C-1.68/FullText.html (s. 2, 6, 7, 9, 13, 14); industry incident report: https://www.canada.ca/en/health-canada/services/consumer-product-safety/report-incident/industry.html
- Toys Regulations: https://laws-lois.justice.gc.ca/eng/regulations/SOR-2011-17/FullText.html (s. 1, 3, 7, 10, 11, 23); Health Canada toy safety guide: https://www.canada.ca/en/health-canada/services/consumer-product-safety/reports-publications/industry-professionals/industry-guide-safety-requirements-children-toys-related-products-summary/guidance-document.html
- Copyright Act: https://laws-lois.justice.gc.ca/eng/acts/C-42/ (s. 3, 27, 31.1, 38.1, 41.25 to 41.27, 64)
- Trademarks Act: https://laws-lois.justice.gc.ca/eng/acts/T-13/ (s. 19, 20, 22)
- Criminal Code: https://laws-lois.justice.gc.ca/eng/acts/C-46/ (s. 84, 99, 102.1, 162.1, 163.1); Bill C-21 in force: https://www.canada.ca/en/public-safety-canada/news/2023/12/legislation-to-reduce-gun-violence-receives-royal-assent.html ; RCMP on replicas: https://rcmp.ca/en/firearms/classes-firearms/specific-types-firearms ; 2026 c. 19: https://laws-lois.justice.gc.ca/eng/AnnualStatutes/2026_19/FullText.html
- Mandatory reporting of Internet child pornography (S.C. 2011, c. 4): https://laws-lois.justice.gc.ca/eng/acts/I-20.7/FullText.html
- Cases: Aubry v. Editions Vice-Versa, [1998] 1 SCR 591: https://decisions.scc-csc.ca/scc-csc/scc-csc/en/item/1608/index.do ; R v Sharpe, 2001 SCC 2: https://decisions.scc-csc.ca/scc-csc/scc-csc/en/1837/1/document.do ; Jones v. Tsige, 2012 ONCA 32: https://www.ontariocourts.ca/decisions/2012/2012ONCA0032.htm

**United States (for later)**
- 17 U.S.C. 512 (DMCA): https://www.law.cornell.edu/uscode/text/17/512 ; DMCA agent directory FAQ: https://www.copyright.gov/dmca-directory/faq.html
- Greg Young Publishing v. Zazzle (C.D. Cal., May 1, 2017): https://newmedialaw.proskauer.com/wp-content/uploads/sites/49/2019/12/Greg-Young-Publishing-v.-Zazzle-May-1-2017.pdf
- Cal. Civ. Code 3344, 3344.1 (read on a mirror): https://california.public.law/codes/civil_code_section_3344 ; NY Civil Rights Law 50, 51, 50-f: https://www.nysenate.gov/legislation/laws/CVR/50
- Illinois BIPA: https://www.ilga.gov/legislation/ilcs/ilcs3.asp?ActID=3004&ChapterID=57 ; Zellmer v. Meta (9th Cir. 2024): https://cdn.ca9.uscourts.gov/datastore/opinions/2024/06/17/22-16925.pdf ; Texas Bus. & Com. Code 503: https://tcss.legis.texas.gov/resources/BC/htm/BC.503.htm ; Washington RCW 19.375: https://app.leg.wa.gov/RCW/default.aspx?cite=19.375&full=true ; COPPA 16 CFR 312: https://www.ecfr.gov/current/title-16/part-312
- CPSIA and LHAMA: https://www.law.cornell.edu/uscode/text/15/2052 , https://www.law.cornell.edu/uscode/text/15/1277 ; 16 CFR 1200, 1500.14, 1500.19: https://www.ecfr.gov/current/title-16
- FAA 9 U.S.C. 2: https://www.law.cornell.edu/uscode/text/9/2 ; AT&T Mobility v. Concepcion (2011): https://www.law.cornell.edu/supremecourt/text/09-893

**European Union (for later)**
- GDPR (EU) 2016/679: https://publications.europa.eu/resource/celex/32016R0679 (recital 51, art. 3, 8, 9, 27)
- General Product Safety Regulation (EU) 2023/988: http://publications.europa.eu/resource/celex/32023R0988 (art. 4, 16, 19); Market Surveillance Regulation 2019/1020 art. 4
- Consumer Rights Directive 2011/83 art. 16(c), Brussels I bis 1215/2012 art. 6, 17 to 19, Unfair Contract Terms Directive 93/13 (read on legislation.gov.uk copies frozen at 2020-12-31): https://www.legislation.gov.uk/eudr/2011/83/article/16

**Apple**
- App Store Review Guidelines (updated 2026-10-16): https://developer.apple.com/app-store/review/guidelines/ (1.1, 1.2, 1.3, 3.1.1, 3.1.2, 3.1.3(e), 5.1.1, 5.1.2, 5.2.1)
- Auto-renewable subscriptions: https://developer.apple.com/app-store/subscriptions/
- Standard Licensed Application EULA: https://www.apple.com/legal/internet-services/itunes/dev/stdeula/
- Age ratings: https://developer.apple.com/help/app-store-connect/reference/app-information/age-ratings-values-and-definitions

**Service providers' public terms**
- Anthropic Commercial Terms: https://www.anthropic.com/legal/commercial-terms ; data retention: https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data
- Meshy terms: https://www.meshy.ai/terms-of-use ; privacy: https://www.meshy.ai/privacy-policy ; acceptable use: https://www.meshy.ai/acceptable-use-policy ; API asset retention: https://docs.meshy.ai/en/api/asset-retention
- Google privacy policy: https://policies.google.com/privacy
- Example content policies from 3D printing services: https://www.shapeways.com/terms-and-conditions ; https://getfiguro.com/pages/faq
