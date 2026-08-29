# ICP, Buying Signals & Scoring

Reference this file whenever running the scout (`SKILL.md` Section 4). Re-check candidates against these tables explicitly — don't approximate from memory.

---

## Ideal Company Profile

Prioritise companies meeting **most** of these criteria (not all — treat as a weighted fit, not a checklist gate):

- 15–300 employees
- Seed to Series C
- Profitable or clearly on a path to profitability at the growth stage
- Recently funded
- Recently launched a product
- Expanding internationally
- Hiring across Growth, Marketing, Operations, or Business Development
- Scaling rapidly (headcount, revenue, or market footprint)

**Target industries**: AI, FinTech, Neobanks, SaaS, Enterprise Software, B2B Technology, Infrastructure/API, Developer Tools, Digital Assets, Web3/crypto protocols, Marketplaces, high-growth D2C, and new/early-stage startups generally where a real signal exists.

Web3, neobanks, and brand-new startups are valid ICP categories, not a stretch — include them on the same footing as the rest of the list. The bar doesn't change for them: a real, dated, verifiable signal and a named decision-maker, same as everything else. Don't add a Web3/neobank/new-startup entry just to check the box — leave the slot empty (or note it as a watch item) if nothing in that category clears the bar on a given run.

A company with 5 of 8 criteria and a strong signal beats a company with 8 of 8 and no signal — fit alone never justifies a recommendation without Section 2 below.

**Prefer smaller and quieter over bigger and louder, all else equal.** Within the 15–300 employee band, actively favor the lower end (roughly 6–60) and rounds that closed with little or no major-press pickup (second-tier funding sites, founder LinkedIn posts, regional/community press) over headline raises covered by TechCrunch, Businesswire, or a VC's own blog. A $150M Series B at a $2B valuation already has inbound from every growth consultant in the market; a 6-person team that just closed $2M almost certainly doesn't. This does lower budget-fit scores in the rubric below — score that honestly rather than inflating it to justify the pick. The case for a smaller company is reduced competition and easier access, not a bigger check.

---

## Buying Signals (the actual filter)

A candidate needs **at least one** dated, verifiable signal to qualify at all. More signals = higher priority. Signals to prioritise:

- Raised funding
- Launched a product
- Entered a new market
- Rebranded
- Hired a GTM leader (CMO, CGO, VP Growth/Marketing/Sales)
- Opened multiple commercial roles at once
- Expanded the team rapidly
- Announced a strategic partnership
- Publicly mentioned AI transformation initiatives
- Publicly mentioned operational scaling challenges (earnings calls, founder interviews, job descriptions hinting at process gaps)
- **Open, unfilled posting for a first commercial hire** — literal titles like "Founding GTM," "Founder's Office – GTM," "Founding AE," "first Sales/BD hire," or "first Marketing hire." Search these titles directly on the YC jobs board and LinkedIn Jobs, not just funding trackers — this is a *forward-looking* signal (the hire hasn't landed yet), and it's the single best window for the pre-hire pitch in the Offer Menu below. Confirm the posting is genuinely open (not filled/expired) before treating it as dated.
- **VC platform/operating-partner content or portfolio guidance urging capital efficiency** — a fund publicly advising portfolio companies to control burn, delay senior GTM/marketing hires, or "do more with less" before their next round. This is a Referral Partner signal, not a Direct Client one: the fund becomes the intro path into multiple portfolio companies that fit the pre-hire pitch at once.

If you can only find "this looks like a good ICP fit" and no dated signal from the list above, it does not go on the shortlist — flag it as a watch-list candidate instead if it's genuinely promising, but don't count it toward the daily 10.

---

## Meiseki Offer Menu (name the specific ask, not just the general service)

Every opportunity needs a named, specific offer — not just "they could use GTM help." Meiseki's core pitch for smaller/earlier-stage companies is **build the smart layer before (or right alongside) the hire, so that hire ramps faster and the company can afford to make it later/leaner.** This is a distinct angle from the fractional-CGO pitch used for larger, better-funded companies — use whichever fits the signal, and say so explicitly.

| Offer | What it is | Best-fit signal |
|---|---|---|
| **AEO Audit & Visibility** | An audit of how the company shows up when buyers ask AI search tools / answer engines (ChatGPT, Perplexity, AI Overviews) about their category — citation gaps, structured-content gaps, website findability. Low-commitment, fast to deliver — usually the wedge/first-touch offer. | Any company with a live product/website but no dedicated marketing function yet; companies about to invest in brand/website work; a natural opener even when the deeper need is BD or GTM. |
| **BD Pitch Books** | Sales enablement collateral — pitch decks, one-pagers, objection-handling scripts, competitive battlecards — built so a new sales/BD hire (or a founder still selling solo) can ramp and close faster. | Open or just-filled first Sales/BD/AE role; "Founding AE" postings; a funding round explicitly earmarked for sales expansion. |
| **GTM Marketing Playbook** | A positioning, channel, and messaging playbook that lets a new marketing hire (or a non-marketer founder) execute from day one instead of starting from a blank page on brand assets. | Open or just-filled first Marketing/Growth/"Founding GTM" role; a founder currently doing marketing ad hoc; a product launch with unproven positioning. |
| **Full-Stack GTM System** | All three combined. | Company hiring 3+ commercial roles at once; a funding round explicitly earmarked for building out the whole GTM function; a VC pushing a standard pre-hire package across several portfolio companies at once (referral-partner angle). |

**How to pick**: match the offer to which role(s) the company is hiring for (or visibly lacks), not to company size alone. A 4-person pre-seed team with an open "Founding GTM" req gets the GTM Playbook pitch; the same team with an open first-AE req gets BD Pitch Books instead. When a company shows multiple open commercial reqs, or a VC is advising several portfolio companies at once, recommend Full-Stack.

Record the chosen offer explicitly in the `Recommended Offer` field (see `output-template.md`) and write the outreach angle and conversation starter to match it — don't default to a generic pitch when a specific one is available.

---

## Problem → Signal Mapping

Use this to write the "business challenges Meiseki could solve" field with real specificity instead of generic language. The rightmost column names the specific offer to lead with — carry that into `Recommended Offer` in the output template, not just the general service angle.

| Trigger signal | Likely underlying problem | Meiseki service angle | Best-fit named offer |
|---|---|---|---|
| Just raised a round | Needs to scale GTM fast without breaking what worked at smaller scale; founder bottleneck risk as team grows | Fractional CGO/CMO, GTM strategy, RevOps | Full-Stack GTM System (or GTM Playbook if the round is small/early) |
| Recently launched product | Positioning/ICP may still be unproven; conversion and messaging not yet optimized | Product Marketing, Go-to-Market, Market Research | AEO Audit & Visibility (wedge) → GTM Marketing Playbook |
| Entering a new market/geo | No local competitive intelligence, unproven positioning, partnership gaps | Competitive Intelligence, Market Research, Partnership Strategy | AEO Audit & Visibility + GTM Marketing Playbook |
| Open/unfilled "Founding GTM," first Marketing hire, or founder doing marketing ad hoc | No positioning/channel playbook exists yet; new hire (or founder) has to invent it from scratch under pressure | Fractional CGO, interim leadership bridge | GTM Marketing Playbook |
| Open/unfilled "Founding AE," first Sales/BD hire | No sales collateral or objection-handling exists yet; new hire has nothing to sell from | RevOps, Business Development process design | BD Pitch Books |
| Opened 3+ commercial roles at once | Scaling BD/sales/marketing simultaneously without a defined process; onboarding and pipeline chaos likely | RevOps, Business Development process design | Full-Stack GTM System |
| Rapid headcount growth generally | Cross-functional inefficiencies, manual processes not built for current scale | Operations Partner, Process Optimisation, AI Workflow Design | Full-Stack GTM System |
| Announced a partnership | Actively building partnership motion — may need a repeatable partnership strategy, not one-off deals | Partnership Strategy, Business Development | BD Pitch Books |
| Public AI-transformation mention | Wants AI adoption but likely lacks a workflow-level implementation plan | AI Workflow Design & Implementation | AEO Audit & Visibility |
| Founder interview mentions "scaling pains" / "wearing too many hats" | Founder bottleneck, no operating system | Fractional COO-style Operations Partner, Executive Decision Support | Full-Stack GTM System |
| VC/operating partner urging portfolio capital efficiency, delayed senior hires | Portfolio companies need to look and sell like they already have a GTM function before they can afford to hire one | Referral Partner motion — Meiseki as the "pre-hire infrastructure" vendor the fund recommends | Full-Stack GTM System (sold across the portfolio) |

---

## Scoring Rubric

Score every shortlisted opportunity 1–10 on both axes before ranking.

**Urgency (1–10)** — how time-boxed is the need?
- 8–10: Signal happened in the last 2–4 weeks, active hiring for the exact role Meiseki could fill on a fractional basis, or a funding round explicitly earmarked for GTM/expansion.
- 5–7: Signal happened in the last 1–3 months, clear need but no explicit deadline pressure.
- 1–4: Signal is older or indirect (e.g. general "high-growth" reputation without a recent dated event).

**Budget fit (1–10)** — can they plausibly afford a fractional engagement?
- 8–10: Recently funded (especially Series A+) with a round large enough to cover fractional/consulting spend, or already profitable at scale.
- 5–7: Funded but early/small round, or profitable but lean — plausible but needs a lower-cost entry point (e.g. a scoped project vs. ongoing fractional retainer).
- 1–4: Pre-seed/bootstrapped with no funding signal and no clear revenue — deprioritise even with a strong pain signal.

Opportunities scoring below ~5 on **both** axes should not make the daily top 10 — they belong on a watch list at most.

---

## Referral Partner Fit (separate lens)

Referral partners aren't scored on urgency/budget the same way — score them on **reach into the ICP** and **relationship warmth**:

- VC Platform/Operating Partners: high reach (see the whole portfolio), warmth depends on whether they run a public platform program vs. purely internal support. **Especially high-value when the fund is publicly pushing capital efficiency or delayed senior hiring** — that's an open door for the Full-Stack GTM System pitch as standard pre-hire infrastructure across the portfolio, not a one-off engagement.
- Startup studios: high reach into pre-seed/seed, often looking for outside operators to plug into portfolio companies.
- Fractional executives (non-competing functions, e.g. fractional CFOs/CTOs): high warmth, moderate reach — natural two-way referral relationship.
- Product/Dev/Design agencies: high reach into growth-stage clients who lack strategy but have execution budget — strong complementary-service fit.
- Executive recruiters: see hiring intent before it's public (e.g. before a GTM leader search is announced) — high-value early-signal source, not just a referral channel.
