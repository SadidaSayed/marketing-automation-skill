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
- **Estimated urgency (1–10)**
- **Estimated budget fit (1–10)**
- **Introduction path** (warm intro route if one exists — mutual connection, portfolio relationship, shared community — or "cold outreach" if none)
- **Recommended first outreach angle** (one sentence: the specific hook, not a generic pitch)
- **Recommended conversation starter** (an actual opening line or question, ready to send/say)
- **Bucket** (Direct Client / Referral Partner / Trigger Opportunity)

---

## Daily Report Structure

1. **Header**: date, and a one-line summary of the day's strongest theme if one emerges (e.g. "Heavy signal day for Series A fintechs entering EU market").
2. **Ranked list of up to 10 opportunities**, highest → lowest likelihood of becoming a paying client (referral partners ranked by likelihood of a warm intro instead).
3. **Bucket tally** at the end: how many direct client / referral partner / trigger opportunities made the list, vs. the 50/30/20 target — flag if a bucket came up short and why (e.g. "referral partner search light today — recruiters are quiet in August").
4. **Watch list (optional, separate section)**: strong ICP fits with no qualifying signal yet — not counted in the 10, but worth re-checking on a future run.
5. **Logging note**: which of today's opportunities (if any) the user wants pushed into Clay (for further enrichment) or Apollo (as Accounts/Contacts/Tasks) — don't write to either system without confirmation unless told this is now standing practice.

---

## Standing Practice: Master Pipeline Spreadsheet (confirmed Aug 2026)

No Google Sheets connector is available in this environment (checked via `ListConnectors` / `SearchMcpRegistry` — only Google Drive exists, and it's file-level only, no cell/row-level sheet editing). The agreed workaround, confirmed by the user: maintain a local master `.xlsx` file and send the whole file via `SendUserFile` after each run, rather than a live-synced Sheet.

**File**: `meiseki-pipeline.xlsx` in the session scratchpad (recreate in the current session's scratchpad if it isn't present — check for it first rather than assuming a path from a prior session). One row per opportunity, one tab (`Pipeline`), columns in this exact order:

`Date Added | Company | Bucket | Region | Industry | Stage / Round | Employees | Decision-maker | Title | Email | LinkedIn | Website | Recent Buying Trigger | Why They're a Strong Fit | Business Challenges Meiseki Could Solve | Recommended First Outreach Angle | Conversation Starter | Urgency (1-10) | Budget Fit (1-10) | Intro Path | Status`

Every run:
1. Load the existing `meiseki-pipeline.xlsx` if the user has one from a prior run in this conversation (don't recreate from scratch and lose earlier rows).
2. **Append** new rows for today's opportunities — never overwrite or remove existing rows. `Status` for new rows defaults to `"Not yet contacted"`; never touch `Status` on existing rows (that's the user's field to edit in their own copy).
3. Keep formatting consistent with prior runs: bold white-on-dark header row, bucket-colored fill on the Bucket column (Direct Client = light green, Referral Partner = light indigo, Trigger Opportunity = light red), Arial 10pt body, frozen header row, autofilter, wrapped text on the long narrative columns.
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
