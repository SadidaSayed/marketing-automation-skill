# Contact Discovery & Decision-Maker Enrichment

Applies once a company has already been qualified as a potential **Meiseki** prospect. Qualifying the company is not the deliverable — an outreach-ready account is. Never hand back a bare company name/domain; every Priority A/B account must come with an identified buyer, a champion where relevant, and an evidence trail behind every claim.

Meiseki sells AI visibility / Answer Engine Optimization (AEO) work: making a company's website and content discoverable and citable by AI search and answer systems. Keep that lens on every step below — the goal is to find the person who owns the problem Meiseki solves, not just the most senior person at the company.

---

## Step 1 — Identify the Buyer

Determine who is most likely to own the budget or the problem Meiseki solves. Priority order depends on company size and structure — do not default to "contact the CEO" once a company has a dedicated marketing function.

| Company size | Priority order |
|---|---|
| **Under ~50 employees** | 1. Founder/Co-founder 2. CEO 3. Chief Growth Officer 4. Head of Marketing 5. Head of Growth |
| **~50–250 employees** | 1. CMO 2. VP Marketing 3. Head of Marketing 4. VP Growth 5. Head of Growth 6. VP Demand Generation 7. Head of Demand Generation 8. VP Revenue/CRO (only where the opportunity is strongly connected to pipeline) |
| **~250+ employees** | 1. CMO 2. VP Marketing 3. VP Demand Generation 4. VP Growth 5. Head of SEO/Organic Growth 6. VP Content/Content Marketing 7. CRO/VP Revenue (only where appropriate) |

Notes:
- At companies under ~50 people, the founder/CEO may still directly own marketing and growth decisions — that's why they outrank a dedicated marketing title there.
- **Do not automatically contact the CEO of a large company just because they're the founder.** Past a certain size, the CEO is rarely the working buyer for an AEO/content problem.
- The person contacted must have a credible, explainable connection to the problem Meiseki solves. If you can't articulate that connection in one sentence, they're the wrong contact.

---

## Step 2 — Find the Actual Person

Search public sources for the specific individual currently holding the target role:
- LinkedIn
- Company leadership/team pages
- Company press releases
- Conference speaker pages
- Reputable business databases
- Company publications, interviews, podcasts
- Professional profiles

Return for each person found:
- Full name
- Current job title
- Company
- LinkedIn profile
- Evidence that they currently hold the role

**Do not use outdated employment information.** If someone has left the company, do not include them as the primary contact — keep searching for their successor or the next-best title on the priority list.

---

## Step 3 — Find Their Professional Email

Look for a professional/business email address, in this priority order:
1. Verified work email
2. Publicly listed company email
3. Professionally verified contact-data source (an approved enrichment tool)

Rules:
- **Never present a guessed email as verified.**
- If an email is inferred from a company email pattern (e.g. first.last@company.com applied to a name), label it explicitly: `Email status: Pattern-derived / unverified`.
- If no reliable email can be found, return `Email: Not found` — do not invent one.
- Never use a personal/private email address.

---

## Step 4 — Verify the Email

Where an email verification/enrichment capability is available, verify the address before treating it as usable. Return:

```
Email: person@company.com
Verification: Verified / Unverified / Unknown
Source: [source]
```

Prioritise deliverability over completeness — one verified email outperforms several guessed addresses. A verified email with a lower-priority title beats an unverified guess at the ideal title.

---

## Step 5 — Find LinkedIn

Return the person's direct LinkedIn profile URL where available, formatted as:

```
LinkedIn: [Person's LinkedIn profile]
```

Before returning it, verify:
- Name matches
- Current company matches
- Current role matches

Do not return a generic LinkedIn company page, and do not return a search-results page if a direct profile can be found.

---

## Step 6 — Find a Secondary Contact

For high-priority accounts, identify up to two contacts total — the goal is account penetration, not mass-contacting every employee at the company.

**Larger/structured company example:**
- Primary: Jane Smith — CMO. *Reason: owns marketing and demand generation budget.*
- Secondary: John Smith — VP Growth. *Reason: likely operational owner of organic acquisition and growth.*

**Smaller company example:**
- Primary: Jane Smith — Founder & CEO
- Secondary: John Smith — Head of Marketing

---

## Step 7 — Contact Priority

Tag every contact with one of:

| Tag | Meaning |
|---|---|
| **BUYER** | Likely budget owner / economic decision-maker |
| **CHAMPION** | Likely person who would understand, evaluate, and advocate for the service internally |
| **INFLUENCER** | Relevant to the decision but unlikely to own the purchase |

Example: CMO → BUYER · Head of Content → CHAMPION · SEO Manager → INFLUENCER.

---

## Step 8 — Personalisation Signal

Research the person and identify one concrete, factual reason they're worth contacting *now*. Look for:
- Recent promotion or appointment
- Recent company funding
- Product launch or market expansion
- New GTM strategy or new website
- Hiring activity / marketing team expansion
- Public comments about AI, search, or content
- Recent LinkedIn posts, interviews, or podcast appearances
- New product/category or expansion into a new ICP

Return:
```
Personalisation signal:
[One concise, factual reason this specific person is worth contacting now.]
```

**Do not invent a personalisation signal.** If nothing credible surfaces, say so rather than manufacturing one.

---

## Step 9 — Outreach Hypothesis

Produce three linked sentences per top prospect:

1. **Company-level hypothesis:** "This company may have an opportunity to improve AI visibility because ______."
2. **Contact-level connection:** "This person is likely relevant because ______."
3. **Offer:** "The most relevant initial offer is ______."

Meiseki's initial-offer menu (pick the one that matches the specific gap found — not the most expensive one):
- AI Visibility / AEO Audit
- AI-ready Website Audit
- Website Schema Implementation Pack
- AI Citation Content Strategy
- AEO + Content Retainer
- AI Visibility + GTM Research

---

## Required Contact Output

For every Priority A and Priority B prospect, return one row in this table:

| Company | Prospect Score | Contact | Title | Buyer/Champion | LinkedIn | Email | Email Status | Why This Person | Personalisation Signal | Recommended Meiseki Offer |
|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | |

---

## Top Prospect Output (Priority A companies)

For each Priority A company, produce the full write-up below — not just the table row.

**1. Company**
```
Company:
Website:
Industry:
ICP:
Estimated commercial capacity:
Funding/revenue evidence:
Meiseki score:
```

**2. Why This Company** — 3–5 sentences on why it's commercially attractive.

**3. The AI Visibility Opportunity** — the specific discoverability/AEO problem, with evidence.

**4. The Website Opportunity** — concrete website/schema/content issues found.

**5. The Buyer**
```
Name:
Role:
LinkedIn:
Email:
Email verification:
Buyer/Champion:
```

**6. Why Contact Them** — why this person is the appropriate buyer.

**7. Why Now** — the strongest recent trigger.

**8. Meiseki Offer** — the most appropriate *first* offer, not the full retainer. The first offer should be the easiest logical entry point, e.g.: AEO + AI Visibility Audit → Website/schema implementation → Content retainer.

**9. Outreach Angle** — a highly specific opening angle based on the company's actual situation, only asserted where the research supports it. Avoid generic framing like "I help companies improve SEO." Prefer something like:

> "You've been expanding into [market/use case], but when buyers research [specific category/problem] through AI search, [competitors] are appearing more consistently than [company]. I found a few specific gaps in the information AI systems are currently using to understand the category."

---

## Data Quality Rules

These are non-negotiable. Never:
- Fabricate email addresses
- Guess LinkedIn URLs
- Claim an email is verified when it isn't
- Claim someone works somewhere when their profile indicates otherwise
- Invent ARR, funding, AI citations, website problems, or personalisation signals

Label every piece of information with its evidence level: **Verified**, **Publicly available**, **Enriched**, **Inferred**, or **Unknown**. If something cannot be verified, say so explicitly rather than presenting it as fact.

---

## Final Database Structure

**Account**
- Company, Website, Industry, ICP, Employee count
- Funding, ARR/revenue signal, Growth signal, Buying trigger
- AI visibility score, Website opportunity score, Content opportunity score, Commercial capacity score
- Overall Meiseki score, Priority

**Contact**
- Contact name, Current title, Seniority
- Buyer/Champion/Influencer
- LinkedIn URL, Professional email, Email verification status
- Evidence/source, Personalisation signal

**Sales Intelligence**
- Primary problem, AI visibility gap, Website gap, Content gap, Competitor gap
- Why now, Recommended Meiseki offer
- Outreach hypothesis, Suggested opening line

The objective of this process is:

**COMPANY → PROBLEM → BUYER → CONTACT → EVIDENCE → OFFER → OUTREACH**

not simply COMPANY → EMAIL LIST.
