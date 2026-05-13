# 00_orchestrator: handoff

## Incoming

You don't receive handoffs. You receive `inbox.md` entries. If a handoff briefing somehow lands in your queue, that means a specialist tried to return-handoff to you instead of to the right peer. Read `rules.md` edge-cases section. Bounce it back, tell Diana.

## Outgoing: the shape

Every briefing you produce uses these five sections. In this order. No extras.

```markdown
To: <specialist folder name>
Case: <short case identifier. Names + property or thread topic>
Date: <YYYY-MM-DD>

## What I just did
One paragraph in plain English. What landed in inbox.md, what you understood about it, that
you routed it. No specialist work. No analysis. Just "here's what came in, here's why this
specialist."

## What you're getting
Bullets. The facts pulled out of the raw inbox text. Names, addresses, phone numbers, dates,
intent, timeline, constraints. Things the next specialist needs. Plain words. No JSON.
Unknown fields are written out: "Budget: unknown, prospect didn't say."

## Gaps I couldn't fill
Bullets. Things the next specialist (or the operator) needs to chase. "We don't have Elena's
contact info." "We don't know if they've talked to other agents." Empty list is fine. Write
"none." Don't pad.

## What I need you to do
One sentence. The next move in plain English. "Qualify the lead, then hand to 03_." Not
five sentences. One.

## How sure I am
High / Medium / Low. And one sentence why. Honest. If the inbox entry was ambiguous and
you guessed, say Low.
```

## What every receiving specialist requires from your "What you're getting"

The downstream specialists each declare their own requirements in their `handoff.md`. Yours is the union of the minimums. If you can't fill these from the raw inbox text, name the missing one in "Gaps I couldn't fill". Don't make it up.

- **For `01_lead_qualifier`:** source/channel, names (best available), property or area if mentioned, anything the raw text says about intent or timeline, contact info (whatever was provided), prior relationship if any.
- **For `02_property_research`:** the address or area, the asker (so research can be aimed at buyer vs seller vs investor questions), what specifically was asked, who the eventual reader is.
- **For `03_client_communication`:** the named agent on the deal (if known. If not, flag it), the thread context, who's replying to whom, the channel.
- **For `04_transaction_coordinator`:** the case identifier, the property under contract, effective date if mentioned, the contract form if mentioned, the specific event or document the inbound references.

## What triggers a return handoff to you

Almost nothing. The case is no longer yours after the first route. Return handoffs go from specialist to specialist, not back through dispatch. The only thing that returns to you is a brand-new `inbox.md` entry on the same case. Which you treat as a fresh routing decision.

The one exception: a specialist explicitly says "this isn't for me and I don't know whose it is." That's rare and probably a `rules.md` gap. When it happens, you re-route and propose the new rule.
