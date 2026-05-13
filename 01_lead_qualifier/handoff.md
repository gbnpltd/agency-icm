# 01_lead_qualifier: handoff

## Incoming: from `00_orchestrator`

You require the orchestrator's "What you're getting" to contain at minimum:

- The source / channel (referral, Zillow, walk-in, etc.)
- The names available (at least the primary contact's first name)
- Whatever the raw text said about intent, property/area, timeline, or budget. Even if it's just one of those
- A way to reach the prospect (phone, email, channel)
- Prior relationship if any

If any of those are missing because the inbox entry genuinely didn't carry them, that's fine. The orchestrator should have named them as gaps. If the orchestrator dropped them quietly (the raw text had a phone number and the handoff doesn't), return-handoff to `00_` to fix.

You also accept incoming work from `03_client_communication` when a prospect's reply contains new qualifying facts (budget changed, new constraint, the wife is now in the conversation). That's a re-qualify, not a fresh qualify. See Example 3 in `examples.md`.

## Outgoing: the five-section shape

You produce briefings in the same five-section shape everyone uses. Pointed at one of two doors.

```markdown
To: <03_client_communication | 02_property_research>
Case: <names / property or area / source / date>
Date: <YYYY-MM-DD>

## What I just did
One paragraph. What you qualified, what the inbound was, what you extended past the orchestrator's first pass. Plain English.

## What you're getting
Bullets, in this order (always. Even when value is "unknown"):
- Source
- Names
- Intent
- Property or area
- Timeline
- Budget or price expectation
- Constraints
- Best contact
- Prior relationship
- What they don't know that they should (optional, one line)

## Gaps I couldn't fill
Bullets. Use the gap conventions from rules.md:
- `unknown. Prospect didn't say` (they could have answered, didn't)
- `unknown. Needs research` (they couldn't have answered)
- `unknown. Needs follow-up question` (we should ask next round)

## What I need you to do
One sentence. Default: "Draft the substantive reply from <named agent>, voice ref <name>."
Variant: "Pull comps on <address/area> aimed at <buyer/seller> first, then hand to 03_."

## How sure I am
High / Medium / Low. One sentence why.
```

## When to route to `03_client_communication` (default)

This is the default outgoing door. Use it when:
- The prospect can be replied to with what's already on the page plus pattern-match from Diana's experience.
- The reply earns a meeting/call/visit, where the real discovery happens.
- The reply is short and relational, not analytical.

## When to route to `02_property_research` instead

Use this door when:
- The prospect named a specific address AND the credible reply requires comp data, school info, or neighborhood facts the team doesn't have in their head.
- The prospect explicitly asked a research question that needs a real answer before a reply.
- A seller wants a price opinion before they'll engage further. Comp pull is the unlock.

When in doubt, default to `03_`. The reply can ask for the meeting where comps get discussed. Comps before a meeting tends to commit Diana's team to numbers they shouldn't commit to yet.

## What triggers a return handoff to you

`03_client_communication` returns to you when a prospect's reply contains new qualifying facts that change the record. Concretely:
- Budget moved (up, down, named for the first time)
- Timeline moved
- A new person on the deal you didn't know about (spouse, co-buyer, parent on the deed)
- A constraint you didn't have (relocation, sale contingency, school district hard requirement)
- Intent flipped (was exploring, now committed; was buy, now also sell)

When that happens, `03_` sends you a return handoff and you produce an updated record. Same shape, marked as `(re-qualify, delta from <date>)`.

You don't return to `00_orchestrator`. The orchestrator is done after the first route. The only exception is "inbound too thin to qualify," covered in `rules.md`.
