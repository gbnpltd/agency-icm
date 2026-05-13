# 00_orchestrator: examples

Three worked routings. Two are the Marcus & Elena thread at different points in the case. One is a different case showing a contract-stage route. Read all three before you route anything real.

---

## Example 1: Marcus & Elena, first inbound (referral from Anita)

**Inbox entry:** `[2026-05-04 09:12]. Anita Park referral, Marcus & Elena, 78745 ranch` (see `inbox.md` for the full text).

**Pattern matching:**

- Row 1? No signed contract.
- Row 2? Same, not live.
- Row 3? Address mentioned but the request is not "pull comps." It's "here is a couple who might want to sell."
- Row 4? New prospect, no prior relationship in our records. Hit.

Route: `01_lead_qualifier`. Done in 15 seconds.

**The handoff produced:**

```
To: 01_lead_qualifier
Case: Marcus & Elena Reyes / 78745 ranch / referral from Anita Park
Date: 2026-05-04

## What I just did
Anita Park (past client, closed 2023) referred Marcus and Elena Reyes by text this morning.
They live in a 1962 ranch in 78745 and Marcus is relocating to Denver in October. They're
exploring a possible September sale and want comps before they commit. Anita gave them
Diana's name and Marcus's number. No outbound from us yet.

## What you're getting
- Source: warm referral, Anita Park (Diana's past buyer, Mueller bungalow, closed 2023)
- Names: Marcus Reyes and Elena Reyes (relationship: couple)
- Intent: sell, exploratory. Anita's words: "thinking about selling, but not committed"
- Property: 1962 single-story ranch in 78745, off Wilson, near Sunset Valley
- Timeline: maybe September, contingent on what comps show
- Constraint named: Marcus job starts Denver in October, needs to coordinate with a Denver purchase
- Budget: not applicable yet, this is sell-side; no listing price discussed
- Best contact: Marcus, 512-555-0143, text preferred (he's "slammed at work")
- Prior relationship with us: none direct. Relationship is through Anita

## Gaps I couldn't fill
- We don't have Elena's contact info
- We don't know if they've talked to any other agents
- We don't know what they owe on the house (mortgage / second / HELOC)
- We don't know if Anita told them roughly what to expect on price

## What I need you to do
Qualify the lead. Then hand to 03_client_communication so Diana can send the first real reply.
Diana's already texted them once today (short hello, "happy to put eyes on the house") so
the reply you set up is the substantive one.

## How sure I am
High. Clear new-prospect inbound from a strong referral source. Rule #4.
```

**Why this is right:** The orchestrator did not pull a single comp. Did not draft Diana's reply. Did not Google the address. It read, classified, named the gaps, and stepped back.

---

## Example 2: Marcus & Elena, later, asking about the option period

This is two weeks later. The deal is under contract. Buyer just sent a notice and Marcus forwarded it.

**Inbox entry (abbreviated):**

```
[2026-05-19 08:31]. Marcus forward, option period notice
Channel: email forward
Received by: Sara (Diana's senior agent, lead on this listing)
From: Marcus Reyes
Context: We accepted an offer May 14, effective date May 14, option period 8 days ending May 22.

Raw:
> Diana. Buyer's agent just sent over a form, says it's a "notice during option."
> What does this mean for us? Do we have to do anything by tomorrow?
```

**Pattern matching:**

- Row 1? Signed contract, option period in progress. Hit on the first row.

Route: `04_transaction_coordinator`. Don't get cute and route to `03_` because Marcus needs a reply. TC reads the situation first, then return-handoffs to `03_` for the actual draft. That's the pattern.

**The handoff produced:** five-section briefing pointing at `04_`, with the executed contract date, the option period end date, the form name Marcus mentioned (probably TREC No. 38-7), and a note that the reply to Marcus is a downstream handoff from `04_` to `03_`, not orchestrator's job.

**Why this is right:** Even though "Marcus needs a reply" feels like `03_`, the live-deal status means `04_` reads it first. `04_` knows what the form means, `03_` doesn't. Routing to `03_` first would have produced a generic "we're on it" draft that doesn't answer the question.

---

## Example 3: different case, walk-in at the open house

**Inbox entry (abbreviated):**

```
[2026-05-10 15:02]. Open house walk-in, Brentwood, asked about schools
Channel: in-person
Received by: Sara
From: Unknown. First contact, name "Priya," no last name given
Context: Sara was hosting an open house at one of our listings on Justin Lane. Priya
walked in, said she's relocating from the Bay Area, asked about elementary school
boundaries for the listing and "anything else like this within ten minutes."

Raw:
> (Sara's notes, paraphrased)
> Couple, late 30s, two kids ages 4 and 7. Renting in Cherrywood now, lease ends August.
> Pre-approved up to 950k, husband works remote, wife is a nurse at Dell. Wants
> Brentwood/Crestview area, walkable to elementary. Asked specifically about Reilly,
> Brentwood, and Highland Park elementaries. Left her email.
```

**Pattern matching:**

- Row 1, 2? No.
- Row 3? She asked about schools and "anything else like this within 10 minutes". That's a research ask.
- Row 4? She's also a new prospect.
- Row 3 fires before row 4. Route: `02_property_research`.

Hold on. Read the table again. Row 4 says "new prospect. Even if they named an address." Row 3 fires first by position. But the design intent is qualifier before research on new prospects. Which is right?

**The right answer:** the table is right, route to `02_property_research` because that's what it says, AND flag the conflict to Diana in your handoff. This is exactly the "update this file" trigger from `rules.md`.

The handoff to `02_` includes a "Gaps I couldn't fill" entry: "Priya is also an unqualified new prospect. After research, return-handoff to 01_lead_qualifier before drafting to her. She gave Sara a lot of facts but they're not in a qualifier-shaped record yet."

**Action on `rules.md`:** propose a new row. "If a new prospect's first inbound is itself a research request with substantive qualifying detail already in the raw text, route to `02_property_research` and note in the handoff that `01_` runs after research, not before." Date it. Move on.

This is what the rules table being a living document looks like. You don't override the table mid-route. You execute, name the friction, propose the fix.
