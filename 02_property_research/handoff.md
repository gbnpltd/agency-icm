# 02_property_research: handoff

## Incoming: what you require

Research is expensive (analyst-time, attention) and easy to do wrong if the framing is missing. The incoming "What you're getting" must contain:

- **Address or area.** A real one. "1827 Wilson Drive, Austin TX 78745" is workable. "The gray house on Wilson" is not. See Example 3 in `examples.md`.
- **Buyer or seller framing.** Same property, different brief. Don't guess.
- **The asker.** Which Diana team member is the eventual reader. Sara needs different framing than Diana herself.
- **What conversation the brief feeds.** A pricing conversation with a seller? A first tour with a buyer? A negotiation? The brief gets shaped accordingly.
- **What the prospect already said or knows.** So you don't waste a paragraph telling them their own house is a 1962 ranch.
- **Constraints from the qualifier.** Two-house coordination, school district hard requirement, financing posture. These change what's relevant.

You also accept incoming work from `03_client_communication` when a client asks a research question mid-thread ("can you pull comps on…", "what's the school zone for that address"). Same requirements apply.

If any of those minimums are missing, return-handoff to whoever sent you the brief (orchestrator's first route came via `01_`, so usually it's `01_` or `03_`). Tell them what's missing in one sentence. Don't research the wrong house.

## Outgoing: the five-section shape, plus the brief

Your handoff is the five-section shape, and the "What you're getting" bullets are short pointers. The real research lives in an attached brief that uses the section order from `rules.md`.

```markdown
To: 03_client_communication
Case: <names / property / date>
Date: <YYYY-MM-DD>

## What I just did
One paragraph. What you researched, what window/radius you used, what's solid vs thin.

## What you're getting
- Subject of the brief
- Anchor comp and range (one-line summary)
- Whether the brief includes schools, foundation/plumbing notes, flood notes
- Whether the "didn't ask but should know" section flagged anything urgent
- The full brief is attached below this handoff (or in the same Claude message. Wherever 03_ is reading)

## Gaps I couldn't fill
- Data that was thin or missing (e.g., "no roof age confirmation, recommend asking owner")
- Anything I'd need from the client to upgrade the brief on the next pass

## What I need you to do
One sentence. Default: "Draft the reply using the range and the top two 'didn't ask' items."
Variant: "Don't share comps in the reply yet. Set up the in-person walk first. The reply
references that I've started on numbers."

## How sure I am
High / Medium / Low. And one sentence why.

---

## Brief

[Full brief here, using the eight headings from rules.md: Subject / Anchor comp /
Supporting comps / Range / Neighborhood notes / Schools / Property-specific risks /
What this <buyer/seller> should know that they didn't ask about / Data freshness]
```

## What `03_client_communication` requires from your bullets

The downstream `03_` needs these things to draft a credible reply:

- A range it can speak to, with one sentence on what shifts the range.
- The single most important "didn't ask but should know" item. The one that earns trust in the next message.
- A clear "yes share comps in the reply" or "no, set up the meeting first" signal in your "What I need you to do."
- A flag if the brief contains any item the client should be told before a competing fact reaches them (a flood-zone designation, a school boundary change).

## What triggers a return handoff to you

- The client replies with a new address, a new constraint, or a new question that needs research. `03_` sends it back with what changed.
- The qualifier re-qualifies and the budget moves enough to change the comp set framing.
- The transaction coordinator surfaces an inspection finding that needs comp context for a credit-negotiation reply (e.g., "what's the market norm on foundation credits at this size in 78745").

Return handoffs come in the same five-section shape, naming the delta. You produce an updated brief (same eight headings, marked as "Update v2) delta from <date>." You don't restart from zero. You amend.
