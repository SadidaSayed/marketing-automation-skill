# marketing-automation

A Claude skill: a generic, tool-agnostic playbook for designing and running marketing automation — lifecycle stages, segmentation, lead scoring, nurture/drip sequences, campaign types, and automation logic (triggers, conditions, actions).

## What it covers

- **Lifecycle model** — awareness → nurture → conversion → retention/onboarding → advocacy
- **Automation logic** — triggers, conditions, actions, and the exit-condition mistakes that cause most broken sequences
- **Sequence design process** — a step-by-step method for building any nurture, onboarding, re-engagement, or win-back sequence
- **Segmentation & lead scoring** — fit vs. engagement axes, decay logic, common scoring mistakes
- **Campaign types reference** — welcome/onboarding, nurture/drip, abandonment, re-engagement, win-back, lifecycle/milestone, transactional-adjacent
- **Metrics & reporting** — what to measure per lifecycle stage, and how to report results credibly rather than as vanity metrics
- **Contact discovery & decision-maker enrichment** — turning a qualified prospect company into an outreach-ready account: buyer identification by company size, contact sourcing/verification, verified email and LinkedIn, contact-priority tagging (buyer/champion/influencer), personalisation signal, and outreach hypothesis

This is intentionally platform-agnostic — the same strategy applies whether execution happens in HubSpot, Marketo, ActiveCampaign, Klaviyo, Customer.io, Braze, Zapier/Make, or a custom system.

## Files

- `SKILL.md` — the main playbook. Start here.
- `templates.md` — sequence structures and copy skeletons by campaign type (generic placeholders — fill in brand/product specifics before sending)
- `segmentation-scoring.md` — segmentation frameworks and lead scoring model design
- `metrics.md` — what to measure per lifecycle stage, benchmark ranges, and reporting discipline
- `contact-discovery-enrichment.md` — turning a qualified company into an outreach-ready account: buyer identification, contact sourcing/verification, personalisation signal, and outreach hypothesis

## How to use

Before applying this to a specific product, establish (from the user or the conversation) what's in `SKILL.md` Section 1: what's being sold and how it's bought, what trigger data is actually available, and which platform (if any) will execute the automation.

Upload all five files in this repo (keep them together, flat, no subfolder) as a skill in Claude, or point Claude at this repo directly.
