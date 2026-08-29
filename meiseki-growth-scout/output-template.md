# Output Format

Reference this file whenever writing up scout results (`SKILL.md` Section 4, step 6).

---

## Per-Opportunity Fields

Every opportunity in the daily list must include all of these fields, in this order. Write "not yet identified" rather than dropping a field.

- **Company**
- **Industry**
- **Stage** (funding stage / profitability status)
- **Employee count**
- **Decision-maker** (name + title)
- **LinkedIn profile** (person, and/or company page)
- **Website**
- **Recent buying trigger** (what happened, and when — must be dated)
- **Why they are a strong fit** (2–3 sentences tying ICP + signal together)
- **Business challenges Meiseki could solve** (specific, using the problem-mapping table in `icp-and-signals.md` — not generic "they could use help with growth")
- **Recommended offer** — one of: `Module A — AEO & Website Audit`, `Module B — BD Pitch Books & Sales Enablement`, `Module C — Marketing GTM Playbook`, or `Module D — Full Intelligence Engine (A to C)` (combine two, e.g. `Module A + Module C`, when a company clearly needs more than one but not the full stack). Pick per the Offer Menu in `icp-and-signals.md` — match to which role(s) they're hiring for or visibly lack, not to company size. Never leave this generic ("GTM help") — name the specific module.
- **Estimated urgency (1–10)**
- **Estimated budget fit (1–10)**
- **Introduction path** (warm intro route if one exists — mutual connection, portfolio relationship, shared community — or "cold outreach" if none)
- **Recommended first outreach angle** (one sentence: the specific hook, not a generic pitch — write it around the Recommended Offer, e.g. lead with the AEO audit as the low-commitment wedge even when the deeper need is BD or GTM, per the sequencing in the Outreach Email Framework below)
- **Recommended conversation starter** (an actual opening line or question, ready to send/say — same rule: match it to the Recommended Offer, don't default to a generic growth-consulting hook)
- **Bucket** (Direct Client / Referral Partner / Trigger Opportunity)

---

## Daily Report Structure

1. **Header**: date, and a one-line summary of the day's strongest theme if one emerges (e.g. "Heavy signal day for Series A fintechs entering EU market").
2. **Ranked list of up to 10 opportunities**, highest → lowest likelihood of becoming a paying client (referral partners ranked by likelihood of a warm intro instead).
3. **Bucket tally** at the end: how many direct client / referral partner / trigger opportunities made the list, vs. the 50/30/20 target — flag if a bucket came up short and why (e.g. "referral partner search light today — recruiters are quiet in August").
4. **Watch list (optional, separate section)**: strong ICP fits with no qualifying signal yet — not counted in the 10, but worth re-checking on a future run.
5. **Logging note**: which of today's opportunities (if any) the user wants pushed into Clay (for further enrichment) or Apollo (as Accounts/Contacts/Tasks) — don't write to either system without confirmation unless told this is now standing practice.

---

## Outreach Email Framework (use with Recommended Offer)

Confirmed Aug 2026: outreach copy should lead with the audit, not a generic pitch, and should name the specific module from the Offer Menu (`icp-and-signals.md`) rather than "growth help" in general. Use this sequencing as the default skeleton for the `Recommended first outreach angle` / `Conversation starter` fields, and for any full draft email the user asks for:

1. **Open on the dated trigger** — the specific funding/launch/hiring signal, named and dated, never a generic compliment.
2. **Lead with Module A (AEO & Website Audit) as the low-commitment wedge whenever it's a plausible fit** — even if the deeper need is Module B or C, "here's what we found when we checked how you show up in AI search results for [category]" is a low-friction, specific, non-salesy opener that doesn't ask for a meeting yet. Skip this step only when the Recommended Offer is Module B or C alone *and* an AEO angle would be a genuine stretch (e.g. an enterprise-only B2B seller with no consumer-facing search surface).
3. **Bridge to the named module that matches their actual hire/gap** — Module B for an open Sales/BD/AE req or active enterprise/investor pitching, Module C for an open Marketing/"Founding GTM" req or a launch burning money without pipeline conversion, Module D for a newly funded team scaling both sales and marketing at once, or a VC-advised portfolio company. Say the module name, don't paraphrase it into vague "support."
4. **Frame the cost-efficiency angle explicitly when the trigger is pre-hire or VC-driven** — "build the system before/alongside the hire so it costs less and the hire ramps faster" is Meiseki's differentiated pitch for smaller/earlier-stage companies; use it whenever the signal is an unfilled req or a capital-efficiency-minded fund, not the fractional-CGO framing meant for larger, better-funded companies.
5. **Close with a low-friction ask** — a short call or a specific artifact offer (e.g. "want the two gaps we found?"), not "let's explore synergies."

Example skeleton (adapt per company, don't send verbatim):

> Subject: [Company]'s [trigger, e.g. "Founding GTM" search] + something we noticed
>
> Hi [Name] — saw [Company] [dated trigger, e.g. "closed a $2M pre-seed last week" / "just posted a Founding GTM role"]. [If Module A-relevant:] Ran a quick check on how [Company] shows up when buyers ask AI search tools about [category] — found [specific, real gap if you have one, otherwise skip this line rather than inventing one].
>
> [Bridge line naming the module, e.g.:] Before that GTM hire lands, we build the positioning/channel playbook so they can execute from day one instead of starting from a blank page — that's the [Recommended Offer, e.g. "Module C — Marketing GTM Playbook"] work we do.
>
> Worth a short call, or want us to send the two gaps we found first?

Never fabricate a specific finding (an AEO gap, a competitor detail) you haven't actually checked — if you haven't run the check, write the email around the trigger and offer without inventing a specific.

---

## Standing Practice: Master Pipeline Spreadsheet (confirmed Aug 2026)

No Google Sheets connector is available in this environment (checked via `ListConnectors` / `SearchMcpRegistry` — only Google Drive exists, and it's file-level only, no cell/row-level sheet editing). The agreed workaround, confirmed by the user: maintain a local master `.xlsx` file and send the whole file via `SendUserFile` after each run, rather than a live-synced Sheet.

**File**: `meiseki-pipeline.xlsx` in the session scratchpad (recreate in the current session's scratchpad if it isn't present — check for it first rather than assuming a path from a prior session). One row per opportunity, one tab (`Pipeline`), **22 columns** in this exact order (updated Aug 2026 to add `Recommended Offer` as column 16 — rows logged before this change will show blank in that column, which is expected, not an error):

`Date Added(1) | Company(2) | Bucket(3) | Region(4) | Industry(5) | Stage / Round(6) | Employees(7) | Decision-maker(8) | Title(9) | Email(10) | LinkedIn(11) | Website(12) | Recent Buying Trigger(13) | Why They're a Strong Fit(14) | Business Challenges Meiseki Could Solve(15) | Recommended Offer(16) | Recommended First Outreach Angle(17) | Conversation Starter(18) | Urgency (1-10)(19) | Budget Fit (1-10)(20) | Intro Path(21) | Status(22)`

Every run:
1. Load the existing `meiseki-pipeline.xlsx` if the user has one from a prior run in this conversation (don't recreate from scratch and lose earlier rows).
2. **Append** new rows for today's opportunities — never overwrite or remove existing rows. `Status` for new rows defaults to `"Not yet contacted"`; never touch `Status` on existing rows (that's the user's field to edit in their own copy).
3. Keep formatting consistent with prior runs: bold white-on-dark header row, bucket-colored fill on the Bucket column (Direct Client = light green, Referral Partner = light indigo, Trigger Opportunity = light red), Arial 10pt body, frozen header row, autofilter, wrapped text on the long narrative columns — **the wrapped narrative columns are now 13, 14, 15, 16, 17, 18** (Recent Buying Trigger through Conversation Starter), one more than before since `Recommended Offer` joined that block.
4. Send the whole updated file via `SendUserFile` each time — this is the deliverable, not just the artifact.

**Known limitation to keep surfacing, not paper over**: this is one-way. The agent has no read access to the user's actual Google Sheet, so if they mark a row "Contacted" or "Closed" in their own copy, the next day's file won't know that and will re-send that row with `Status = "Not yet contacted"` unless the user tells the agent what changed. Don't silently overwrite a status the user might have set — ask if unsure, and mention this limitation again if the user seems to expect live two-way sync.

---

## Field Notes for Logging to Apollo (once confirmed)

When the user confirms an opportunity should be logged:

- **Account** = the Company, with industry/employee count/website as account fields
- **Contact** = the Decision-maker, linked to the Account
- **Label** = the Bucket (`direct-client`, `referral-partner`, `trigger-opportunity`) plus an urgency tier if useful (e.g. `urgent`)
- **Task** = the Recommended first outreach angle, due-dated for follow-up
- Do not create an Apollo Sequence until the user has actually decided to run outreach — logging the Account/Contact/Task is enough at research stage.
