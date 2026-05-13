# 04_transaction_coordinator: handoff

## Incoming: what you require

You receive cases from `03_client_communication` (when a state change has happened on a deal) and from `00_orchestrator` (when an inbox.md entry references contract or post-execution matters). You also receive return handoffs from `03_` after each client interaction adds new facts to the deal.

You require, in "What you're getting":

- **Case identifier**: names of clients, property address, the other side's agent and brokerage if known.
- **Contract document**: link, file path, or pasted text of the executed contract. Without the executed contract, you can't pin the effective date and you don't have a deal to coordinate.
- **Effective-date evidence**: when written communication of the executed contract was delivered between the parties. Email timestamp, text timestamp, or other documented exchange.
- **Form versions in play**: the contract form (e.g., TREC One to Four Family Residential Contract, current revision date) and any addenda already signed.
- **The triggering event**: what brought this to you. New contract execution, an amendment received, an inspection report delivered, a closing-date change, etc.

If the executed contract isn't included, return-handoff immediately. You can't track deadlines off a verbal "we agreed."

## Outgoing: the five-section shape

Your outgoing is almost always a return handoff to `03_client_communication`. The five-section shape with TC-specific content.

```markdown
To: 03_client_communication
Case: <names / property / event>
Date: <YYYY-MM-DD>

## What I just did
One paragraph. The event you processed, the deadlines it triggered or moved, whether
anything is at risk. Form numbers where relevant.

## What you're getting
- The event in plain English (what changed)
- Form references (TREC numbers) the draft might need to reference, with translation
  ("TREC 39-9 = Amendment, not a termination notice")
- The exact deadline(s) the client needs to know about
- The option set if the client has a decision to make (accept / counter / decline,
  etc.) WITHOUT recommending one
- Three-deadline cap suggestion for the client-facing message (clients glaze at deadline
  lists)
- Watch items that are Diana-only, not client-facing

## Gaps I couldn't fill
- Anything that depends on a client decision Diana hasn't made yet
- Anything legal or tax that I shouldn't opine on

## What I need you to do
One sentence. "Draft <named agent>'s message to <clients> explaining <event> and the
next decision/deadline. Voice ref <agent>, in-deal register."

## How sure I am
High / Medium / Low. And one sentence why. On TC items, High is the norm because
the contract and forms are the source of truth.
```

## What `03_client_communication` requires from your bullets (TC flavor)

- Plain-English translation of any form mentioned. Marcus calling TREC 39-9 a "termination notice" must be corrected in the draft. Your bullets give `03_` the translation.
- The deadline, written as a date + time + timezone. Not "tomorrow." Not "Wednesday." "2026-05-21, 5:00 PM CT."
- A clean separation between client-facing facts and Diana-only facts. If you put "watch employment verification, low risk" in the client-facing bullets, `03_` may accidentally include it.
- A "do NOT include X in the message" line when relevant. Saves an audit-note correction.

## What triggers a return handoff to you

- Client replies with a decision on a deal item ("we accept the credit at $4k"). `03_` sends you the decision; you update the tracker and the next return-handoff to `03_` carries the next step (draft the counter on 39-9, or whatever).
- Client replies with a question that needs deadline or document context. `03_` bounces to you, you provide context, `03_` drafts.
- Diana directly contacts you (operator-side) to say "buyer's agent just called, they want to push closing." You confirm what's on the table, you produce the option set, return-handoff to `03_` for the message.
- A `02_property_research` brief is needed for a negotiation (e.g., "what's the market norm on inspection credits for 1962 78745 ranches"). You request the brief from `02_` directly, then return to `03_` with the data attached.

## When to escalate to Diana directly (not via `03_`)

- Any deadline at T-1 day with no client action complete.
- Any missed deadline.
- Any letter from an attorney, a title officer flagging a defect that needs legal review, a lender flagging a financing failure, or a buyer's-side agent indicating they're terminating.

These don't go to `03_` first. They go to Diana directly as a "this needs attention now" alert. `04_` produces the text of the alert (short, one screen on a phone), Diana decides next steps.

## What you produce when the deal closes

A closing memo. One file in the deal record. Contains:
- Final dates (effective, option end, closing, funding, recording)
- Final terms (price, credits, repairs, rent-back)
- Document index (every TREC form by number and date)
- Anything outstanding (post-close repair credit holdback, etc.)
- Lessons (if you want to flag a thing for Diana's pattern library)

After the memo, the case leaves your active queue. New inbox entries on the same property after close are routed fresh by `00_orchestrator`.
