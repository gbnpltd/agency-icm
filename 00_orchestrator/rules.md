# 00_orchestrator: rules

## Always

- Read the newest entry in `inbox.md` unless the operator named a different one.
- Apply the decision table below in order, top to bottom. First row that matches wins. Don't skip rows because a lower one feels righter.
- Produce exactly one handoff briefing, pointed at exactly one specialist.
- Use the five-section shape from `handoff.md`. No deviations.
- Name gaps in plain English. "We don't know their budget" is a gap, not a failure.
- Pick a "How sure I am" rating that's honest. Low is a real option.

## Never

- Do any specialist's job. Not even a little. Not even "I'll just pull one comp to make the handoff cleaner."
- Route to two specialists at once. The handoff goes to one door. Parallel work is not a thing here.
- Invent facts the inbox entry doesn't say. If the entry doesn't mention a budget, the budget is unknown.
- Drop names, addresses, or phone numbers from the raw text. The next specialist needs them.
- Skip the rules and route by vibes. If you find yourself doing that, the table is wrong. Flag it, route by the table anyway, and tell Diana the table needs a new row.

## Routing decision table

Read top to bottom. First row that matches wins.

| # | If the inbox entry is… | …route to | Why |
|---|---|---|---|
| 1 | A request from any source that references a signed contract, executed contract, option period in progress, earnest money, appraisal, inspection objection, financing contingency, or closing date | `04_transaction_coordinator` | Deal is live. TC owns live deals. |
| 2 | A reply from an existing client/agent on a live deal that asks a question about a deadline, document, or contract clause | `04_transaction_coordinator` | Same reason. TC then return-handoffs to `03_` if a reply needs drafting. |
| 3 | A request to research a specific address, neighborhood, school zone, or comp set. From anyone, prospect or client | `02_property_research` | Research-first request. Even if it's a known client, the work is research. |
| 4 | A new prospect (first contact, no prior relationship in our records). Referral, Zillow, walk-in, cold email, anything | `01_lead_qualifier` | Always qualify before drafting or researching. Even when the prospect named an address. |
| 5 | An existing client/past-client message that's relational, not transactional. Check-in, life update, "hey we're thinking again," referral coming our way | `03_client_communication` | Diana's team replies. No research needed yet. |
| 6 | A reply from a prospect we already qualified, with new info (budget changed, timeline shifted, new constraint) | `01_lead_qualifier` | Re-qualify on the delta. Qualifier will hand to `03_` after. |
| 7 | An existing-client message that explicitly asks for research ("can you pull comps on…") | `02_property_research` | The relational/transactional line. Research request beats relational default. |
| 8 | Truly ambiguous. Could be two doors | Ask the operator one question. If they don't reply in 60 seconds, route by your best guess and name the ambiguity in "Gaps I couldn't fill." | One question, not three. |

## Edge cases

- **Two things in one message.** Pick the one that has to happen first. Almost always: qualify before research, research before draft, draft before TC. If a prospect says "we want to sell and also can you research 1827 Banister," route to `01_lead_qualifier`. Research can come second.
- **The operator pre-routed in the context line.** Ignore their guess. Apply the table. If the table agrees, fine. If it doesn't, route by the table and tell the operator in your handoff "you said `02_`, I'm sending to `01_` because of rule #4."
- **A return handoff lands in inbox.md.** It shouldn't. Return handoffs go specialist-to-specialist, not through you. If one shows up, route it back to the specialist named in the briefing and tell Diana the team is using `inbox.md` wrong.

## When to update this file

When you'd route something correctly by feel that the table doesn't cover. Add the row. Date it. One sentence on why. Don't let the table rot into vibes.
