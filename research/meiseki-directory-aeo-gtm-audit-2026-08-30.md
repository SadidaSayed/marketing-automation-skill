# Meiseki — Directory-Sourced AEO / Schema / GTM Gap Audit
**Run date:** 2026-08-30 | **Discovery method:** B2B directory sourcing (G2, Capterra, TrustRadius) — deliberately targeting the "Contenders / Niche" quadrant (real, decision-capable, review-verified companies) rather than category Leaders or newly-funded companies. Funding is reported only as evidence of decision-capability, not as the selection trigger.

**A constraint to state upfront, honestly:** this session cannot fetch raw page source or company websites directly (network egress policy blocks it — confirmed via direct test). That means I cannot literally open a page and check for `<script type="application/ld+json">` Organization/Product/FAQPage/Review schema tags. What follows instead is built from: (1) what each company's own indexed content actually returns in search (comparison pages, FAQ pages, pricing pages — their presence/absence is a real, observable proxy for whether structured, citable content exists at all), and (2) whether each company shows up when the exact commercial-intent prompts an AI engine would field are run. Every schema-specific claim below is marked **Unknown/Recommend Direct Crawl** rather than asserted — that's the first deliverable inside the AI Search Visibility Audit offer itself.

**Fact key:** 🟢 Observed Fact · 🟡 Reasonable Inference · ⚪ Unknown/Unverified

---

## SECTION 1: RANKED EXECUTIVE SUMMARY TABLE

| Rank | Company | Website | Industry | Directory Source | Core Gap Found | Decision Maker | Title | Email/Pattern | LinkedIn | Score |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Pemo | pemo.io | Fintech — Spend Management | G2 (Expense Management) | Zero owned comparison/AEO content — invisible against Ramp/Brex/Navan | Ayham Gorani | Co-Founder & CEO | ayham@pemo.io | [linkedin](https://www.linkedin.com/in/ayhamg/) | 76 — HIGH |
| 2 | GTM Buddy | gtmbuddy.ai | B2B SaaS — Sales Enablement | G2/TrustRadius (Sales Enablement) | Has comparison pages but zero citation authority in general category answers | Sreedhar Peddineni | Co-Founder & CEO | sreedhar.peddineni@gtmbuddy.ai | [linkedin](https://www.linkedin.com/in/sreedharpeddineni/) | 76 — HIGH |
| 3 | Webexpenses | webexpenses.com | Fintech — Expense Management | TrustRadius/GetApp/Capterra | Decent owned content, still loses the "default recommendation" slot | Andrew Lowerson | Head of Marketing | andrew.lowerson@webexpenses.com | [linkedin](https://uk.linkedin.com/in/andrew-lowerson) | 73 — POTENTIAL |
| 4 | Scrut Automation | scrut.io | Specialist B2B Tech — GRC/Compliance | G2 (Compliance Automation) | No public pricing anywhere — the single biggest AEO killer in this batch | Aayush Ghosh Choudhury | Co-Founder & CEO | aayush@scrut.io | [linkedin](https://www.linkedin.com/in/aayushghoshc/) | 71 — POTENTIAL |

---

## SECTION 2: PROSPECT INTELLIGENCE & OUTREACH CARDS

### 1. Pemo (Score: 76/100)
- **Company Website:** pemo.io
- **Target Decision Maker:** Ayham Gorani, Co-Founder & CEO — ⚪ no Head of Marketing/CMO surfaced in search despite explicit queries; at ~60 employees Pemo sits right at the ICP's 50-employee contact-selection threshold, so CEO is used as the accessible fallback, not a confirmed "right" contact.
- **LinkedIn Profile:** https://www.linkedin.com/in/ayhamg/
- **Corporate Email:** ayham@pemo.io — pattern `[first]@pemo.io`
- **Email Verification Status:** Pattern Inferred (RocketReach: `[first]@pemo.io` used ~89.2% of identified pemo.io addresses)

- **Why Now (Directory Finding):** 🟢 Found via G2's Expense Management category, where Pemo is cited specifically for "strong customer support and ease of setup" — i.e., real reviewers, real usage, but a minor/secondary mention, not part of the primary recommendation set. 🟢 Company is real and decision-capable: $19M total raised ($12M seed 2022 + $7M pre-Series A), 60 employees, 4,000+ business customers, ~$380M in annualized transaction volume, expanding into Saudi Arabia.
- **What I Found — AEO Gap:** Running the exact comparison query pattern buyers and AI engines use ("Pemo pricing FAQ vs Ramp Brex comparison") returned **zero results mentioning Pemo at all** — not a single owned "Pemo vs Ramp" or "Pemo vs Brex" page, and no FAQ page surfaced. Ramp, by contrast, runs a dedicated `ramp.com/versus/brex` machine-readable comparison page built specifically to be cited by AI engines. Pemo has no equivalent — it is not competing for the comparison-query layer at all.
- **What I Found — Website Schema:** ⚪ Unknown/Recommend Direct Crawl — cannot verify JSON-LD Organization/Product/FAQPage/Review markup without page-source access. 🟡 Reasonable Inference: the total absence of an indexed FAQ or comparison page (which is what FAQPage/Product schema is normally attached to) suggests there is little to no structured content for such markup to sit on in the first place — the content gap likely precedes the schema gap.
- **What I Found — GTM Website Gap:** 🟡 No public-facing competitive positioning against the category's default answer (Ramp/Brex/Navan) found anywhere on pemo.io in search-indexed form, despite Pemo having a genuinely differentiated regional angle (MENA/Pakistan-focused, AED-native, SME-friendly) that a comparison page could credibly win on.
- **AI Visibility Gap Summary:** Tested "best expense management software mid-market 2026" — Ramp is named "the default," with Brex/Navan as alternates; Pemo appears only once, embedded in a G2-sourced aside, not in any primary AI-generated recommendation.
- **Likely Problem:** Real product, real regional differentiation, real customers — but a content and technical AEO infrastructure that hasn't been built at all, so AI engines have nothing of Pemo's own to cite.
- **Best Meiseki Offer:** AI Search Visibility Audit
- **Why This Service:** Pemo doesn't need a positioning fix — its MENA-native angle is a real wedge against Ramp/Brex, who aren't built for that market. It needs the foundational AEO infrastructure (comparison pages, FAQ schema, structured pricing content) that simply doesn't exist yet, which is exactly the audit-to-roadmap arc this offer is built for.

- **Personalized Cold Email & LinkedIn Hook:**
  > Subject: Quick question re: Pemo's AI search footprint
  > "Hi Ayham, I noticed Pemo has scaled to 4,000+ businesses and $380M+ in processed volume with zero owned 'Pemo vs Ramp' or comparison content anywhere online, which often means AI engines default to citing Ramp and Brex even for the MENA-based businesses Pemo is actually built for, creating an opportunity to own that comparison layer before a global competitor localizes into the region."

- **Sources & Verification:**
  - Directory Source: https://learn.g2.com/expense-management-software-for-mid-market-teams
  - Trigger/Background Source: https://www.menabytes.com/pemo-pre-series-a/ ; https://www.finsmes.com/2024/11/pemo-raises-usd7m-in-funding.html
  - Prompts Tested: "best expense management software mid-market 2026", "Pemo.io pricing FAQ vs Ramp Brex comparison page"
  - Competitors Winning Citation: Ramp, Brex, Navan

---

### 2. GTM Buddy (Score: 76/100)
- **Company Website:** gtmbuddy.ai
- **Target Decision Maker:** Sreedhar Peddineni, Co-Founder & CEO — ⚪ no dedicated marketing-title contact surfaced; employee count is reported between 44–61 depending on source (right at the ICP threshold), and Peddineni is the company's visible spokesperson (Forbes Technology Council, active LinkedIn presence), making him the practically accessible contact.
- **LinkedIn Profile:** https://www.linkedin.com/in/sreedharpeddineni/
- **Corporate Email:** sreedhar.peddineni@gtmbuddy.ai — pattern `[first].[last]@gtmbuddy.ai`
- **Email Verification Status:** Pattern Inferred (LeadIQ/RocketReach: `First.Last@gtmbuddy.ai` used ~74% of identified addresses)

- **Why Now (Directory Finding):** 🟢 Found in the Sales Enablement category on G2/TrustRadius against Highspot, Gong, Seismic. 🟢 GTM Buddy has done real GEO/AEO work already — it runs a dedicated `/compare-enablement-platforms` hub and a `/lp/highspot-alternatives-competitors` landing page, built specifically to compete for comparison-intent queries. 🟢 $10M total raised (incl. $8M Series A, Apr 2024), Series A stage.
- **What I Found — AEO Gap:** Despite the comparison-page investment, GTM Buddy is **completely absent** from the general "best AI sales enablement software 2026" recommendation set — that query surfaced Spekit, Mindtickle, Highspot, Seismic, Allego, Showpad, Salesforce Einstein, and Cirrus Insight, with no mention of GTM Buddy at all. This is a citation-authority gap, not a content-existence gap: the right content type exists, but isn't earning inclusion in the answer.
- **What I Found — Website Schema:** ⚪ Unknown/Recommend Direct Crawl. 🟡 Reasonable Inference: because comparison pages exist and are indexed (they surfaced directly in search), some baseline technical SEO is working; the gap more likely sits in backlink/citation authority, structured Review/AggregateRating schema tied to their G2 profile (29 reviews vs. Highspot's 188), or FAQPage markup depth rather than total content absence.
- **What I Found — GTM Website Gap:** 🟢 G2 review-count asymmetry is stark and real: GTM Buddy has 29 reviews at 4.5 stars vs. Highspot's 188 reviews at 4.7 — review volume is itself a trust/authority signal AI engines weight when selecting which vendors to name in a "best of" answer.
- **AI Visibility Gap Summary:** Right content strategy, wrong result — GTM Buddy is optimizing for the comparison-query layer correctly but isn't breaking into the head-term category answer where most buyer research actually starts.
- **Likely Problem:** An authority/trust-signal gap (review volume, backlink profile, possibly structured data depth) sitting on top of an otherwise correct content strategy — the kind of gap a technical AEO audit is built to isolate.
- **Best Meiseki Offer:** AI Search Visibility Audit
- **Why This Service:** GTM Buddy already believes in AEO — it's the one company in this batch that's building the right content type. The audit's job here isn't to convince them AEO matters, it's to diagnose precisely why the investment isn't converting to citations yet (review volume, schema depth, or backlink authority) and fix that specific bottleneck.

- **Personalized Cold Email & LinkedIn Hook:**
  > Subject: Quick question re: GTM Buddy's comparison pages
  > "Hi Sreedhar, I noticed GTM Buddy built dedicated Highspot and Gong comparison pages, which often means the content strategy is right but citation authority isn't there yet — we ran 'best AI sales enablement platform 2026' and GTM Buddy didn't surface once, even against players with far less differentiated positioning — creating an opportunity to find exactly what's blocking citation before that content investment goes to waste."

- **Sources & Verification:**
  - Directory Source: G2/TrustRadius Sales Enablement category (via https://www.g2.com/products/gtm-buddy-gtm-buddy/reviews and https://www.gartner.com/reviews/market/revenue-enablement-platforms/compare/gtm-buddy-vs-highspot)
  - Trigger/Background Source: https://venturebeat.com/ai/gtm-buddy-raises-8-million-to-fix-leaky-b2b-sales-funnels
  - Prompts Tested: "best AI sales enablement software 2026", "gtmbuddy.ai pricing FAQ vs Highspot Gong comparison page"
  - Competitors Winning Citation: Highspot, Seismic, Gong, Mindtickle, Spekit

---

### 3. Webexpenses (Score: 73/100)
- **Company Website:** webexpenses.com
- **Target Decision Maker:** Andrew Lowerson, Head of Marketing (per Webexpenses org chart) — ⚪ flag: a separate LinkedIn snippet for the same name also references a "Senior Product Marketing Manager at Quantios" role; current employment status should be re-confirmed before outreach.
- **LinkedIn Profile:** https://uk.linkedin.com/in/andrew-lowerson (⚪ exact profile match not independently confirmed against the Webexpenses role)
- **Corporate Email:** andrew.lowerson@webexpenses.com — pattern `[first].[last]@webexpenses.com`
- **Email Verification Status:** Pattern Inferred (RocketReach: `first.last@webexpenses.com` used 100% of identified addresses)

- **Why Now (Directory Finding):** 🟢 Found via TrustRadius/GetApp/Capterra comparison listings against SAP Concur — Webexpenses has 2,851 verified reviews on TrustRadius alone. 🟢 PE-backed: Tenzing acquired/invested in Webexpenses from prior owner K1 Investment Management, explicitly to fund further sales, marketing, and internationalization growth. 🟢 80+ employees across UK/Australia/US, 1,800+ blue-chip clients (Ryanair, Admiral Insurance, Pets at Home, Adecco, Miele).
- **What I Found — AEO Gap:** Unlike Pemo, Webexpenses actually **does** own comparison content — `webexpenses.com/blog/webexpenses-vs-sap-concur-comparison/` and a "top 3 alternatives to SAP Concur" post both exist and are indexed, and pricing is public (£5/active user/month). Despite that, when the query is broadened to "best expense management mid-market," the AI-search proxy still names Ramp as "the default" and Brex/Navan as the alternates — Webexpenses is mentioned only in a satisfaction-ranking aside ("Rippling Spend, Navan, Webexpenses, and Expensify stand out for the highest user satisfaction"), never as a top-line recommendation.
- **What I Found — Website Schema:** ⚪ Unknown/Recommend Direct Crawl. 🟡 Reasonable Inference: given indexed comparison content and public pricing already exist, the likely constraint is less "no structured content" and more that Product/Offer schema (if present) isn't strong enough to compete with Ramp/Navan's scale of content and backlinks — this is squarely a "verify via crawl" item, not a guess.
- **What I Found — GTM Website Gap:** 🟡 Webexpenses' own comparison content targets SAP Concur specifically (an enterprise incumbent), not Ramp/Brex/Navan (the modern mid-market default) — a possible category-mismatch: they're fighting the wrong competitor in their own content.
- **AI Visibility Gap Summary:** Content and pricing transparency are both in place — the gap is that Webexpenses is defending against yesterday's competitor (SAP Concur) while the AI-cited default has shifted to Ramp/Navan.
- **Likely Problem:** A competitive-intelligence gap more than a pure content gap — Webexpenses invested in the right content format but aimed it at the wrong target.
- **Best Meiseki Offer:** Competitive Intelligence
- **Why This Service:** Webexpenses has already validated that comparison content works for them — the question isn't "should we build this," it's "are we building it against the right competitor." A Competitive Intelligence engagement mapping who's actually winning the AI-cited default slot (Ramp/Navan, not SAP Concur) redirects an already-working content motion toward the fight that matters now.

- **Personalized Cold Email & LinkedIn Hook:**
  > Subject: Quick question re: your SAP Concur comparison content
  > "Hi Andrew, I noticed Webexpenses has strong owned comparison content against SAP Concur, which often means that content stops working once the AI-cited 'default' shifts to a newer competitor — right now Ramp holds that slot, not Concur — creating an opportunity to redirect Tenzing's growth investment at the fight you're actually losing today."

- **Sources & Verification:**
  - Directory Source: https://www.trustradius.com/compare-products/sap-concur-vs-webexpenses ; https://www.getapp.com/finance-accounting-software/a/concur-travel-expense/compare/webexpenses/
  - Trigger/Background Source: https://tenzing.pe/news/webexpenses-partners-with-tenzing-to-revolutionise-expense-management/
  - Prompts Tested: "best expense management software mid-market 2026", "Webexpenses.com pricing FAQ vs SAP Concur comparison page"
  - Competitors Winning Citation: Ramp, Brex, Navan (general query); SAP Concur (Webexpenses' own targeted content)

---

### 4. Scrut Automation (Score: 71/100)
- **Company Website:** scrut.io
- **Target Decision Maker:** Aayush Ghosh Choudhury, Co-Founder & CEO — ⚪ no marketing-title contact surfaced and employee count could not be independently confirmed; CEO used as the accessible fallback.
- **LinkedIn Profile:** https://www.linkedin.com/in/aayushghoshc/
- **Corporate Email:** aayush@scrut.io — pattern `[first]@scrut.io`
- **Email Verification Status:** Pattern Inferred (RocketReach: `[first]@scrut.io` used ~74.4% of identified addresses)

- **Why Now (Directory Finding):** 🟢 Found via G2's Compliance Automation / SOC 2 category, directly benchmarked against Vanta and Drata. 🟢 $20.5M total raised across two Series A closes (MassMutual Ventures, then Lightspeed Venture Partners), positioned for tech-first mid-market GRC programs. 🟢 Genuine product differentiation exists: all frameworks/modules bundled into one subscription (vs. Vanta/Drata charging $1,500–$8,000 per additional framework) and vendor risk management included at no extra cost.
- **What I Found — AEO Gap:** The single clearest, most verifiable gap in this entire batch: **Scrut does not publish pricing anywhere on its site** — every independent comparison source confirms you must book a demo to get a number, while Vanta and Drata both publish at least indicative/framework-level pricing. "How much does Scrut cost" is a top-tier commercial-intent query pattern, and Scrut has made itself structurally unanswerable to it.
- **What I Found — Website Schema:** ⚪ Unknown/Recommend Direct Crawl. 🟡 Reasonable Inference: without a pricing page, there is no page for Offer/Product-with-price schema to attach to in the first place for the pricing use case specifically — this is a content-architecture gap that would block schema regardless of technical implementation quality elsewhere on the site.
- **What I Found — GTM Website Gap:** 🟢 Third parties, including a direct competitor's own blog (Sprinto publishes "Vanta vs Drata vs Scrut" comparison content), are the ones authoring the comparative narrative about Scrut — Scrut does not appear to control its own comparison-page real estate against Vanta/Drata the way GTM Buddy does against Highspot/Gong.
- **AI Visibility Gap Summary:** Scrut has a real, bundled-pricing differentiation story that would be a strong comparison-query answer — "which GRC platform doesn't charge per framework" — but because pricing isn't published anywhere, no AI engine can complete that answer using Scrut's own numbers, so the comparison narrative defaults to whatever third parties (including a competitor) have already written.
- **Likely Problem:** A GTM/pricing-strategy decision (gated pricing, sales-assisted-only motion) is actively working against AI-search visibility, and the content vacuum it creates is being filled by competitor-controlled narrative.
- **Best Meiseki Offer:** GTM Diagnostic
- **Why This Service:** The core issue here isn't a content or schema fix — it's a GTM-motion decision (why is pricing gated at all, and does that still serve the business at this stage) that has to be resolved before any AEO content work can be built on top of it. A GTM Diagnostic is the right first move; an AI Search Visibility Audit only becomes useful once the pricing-disclosure question is answered.

- **Personalized Cold Email & LinkedIn Hook:**
  > Subject: Quick question re: Scrut's pricing page
  > "Hi Aayush, I noticed Scrut bundles every framework into one subscription — a genuinely differentiated answer to Vanta and Drata's per-framework fees — but with no public pricing page, which often means that story can't be told by AI search at all, leaving Sprinto's own comparison blog to define how buyers see Scrut instead, creating an opportunity to reclaim that narrative before your next funding-driven growth push."

- **Sources & Verification:**
  - Directory Source: https://www.g2.com/compare/drata-vs-scrut-automation
  - Trigger/Background Source: https://tracxn.com/d/companies/scrut (funding history)
  - Prompts Tested: "best SOC 2 compliance automation software 2026 Vanta Drata alternatives Scrut", "scrut.io pricing FAQ vs Vanta Drata comparison page"
  - Competitors Winning Citation: Vanta, Drata, Sprinto

---

## Methodology & Limitations (read before outreach)

1. **No direct page-source access in this environment.** Every "Website Schema" finding above is marked Unknown/Recommend Direct Crawl and backed only by a Reasonable Inference from indexed-content presence/absence — not a literal JSON-LD read. Treat the schema line in each card as a hypothesis for the audit to confirm, not a delivered finding.
2. **Directory sourcing intentionally targeted the "Contenders/Niche" quadrant** (real review volume, real customers, below the G2/Capterra category Leaders) rather than newest-funded companies — this is a different selection lens from the earlier funding-triggered batch, and funding data here is supporting evidence of decision-capability only.
3. **Emails are inferred patterns**, not verified mailboxes — verify via Hunter.io/NeverBounce before sending, and specifically re-confirm Andrew Lowerson's current employer given the conflicting LinkedIn snippet.
4. **AI-visibility findings** are built from organic search/listicle synthesis as a grounded proxy for ChatGPT/Perplexity/Claude/Gemini behavior, not a literal transcript from those four engines — re-run the listed prompts against each live engine before finalizing any client-facing audit.
