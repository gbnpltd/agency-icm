# 04_transaction_coordinator: examples

Three worked TC interactions. All Marcus & Elena, three points in the contract lifecycle, to show what the loop with `03_client_communication` looks like end-to-end.

Form numbers and date math are illustrative shapes. Real deals get real form versions read on the day.

---

## Example 1: Marcus & Elena, contract executed, deadline tracker initialised

**Incoming:** `03_client_communication` handoff. Diana's team got an offer accepted at $621,000. Buyer's agent emailed the fully executed contract PDF at 4:12 PM on 2026-05-14. Diana's email reply confirming receipt timestamped 4:18 PM same day. Option period: 7 days. Option fee: $300. Earnest money: $6,210 (1%).

**Effective date determination:** the executed contract was delivered between the parties at 4:12 PM on 2026-05-14 (buyer's agent's email) and acknowledged at 4:18 PM same day. Effective date = 2026-05-14. Documented.

**The deadline tracker, day 1:**

```
Case: Marcus & Elena Reyes / 78745 ranch / Buyer: T. Nguyen
Effective date: 2026-05-14 (confirmed by buyer's agent email 4:12 PM, Diana ack 4:18 PM)

1. Option period end: 2026-05-21, 5:00 PM CT  [day 7]                          [green]
2. Option fee receipt: due to seller's broker by 2026-05-17 (3 days)
   - $300 expected, not yet received                                            [green]
3. Earnest money: $6,210 due to title company by 2026-05-17                     [green]
4. Inspection: typically completed within option period; buyer's agent
   indicated inspector booked for 2026-05-18                                   [green]
5. Inspection objection / amendment deadline: 2026-05-21, 5:00 PM CT
   (same as option end)                                                         [green]
6. Third-party financing addendum (TREC 40-11) termination deadline:
   2026-06-04 (21 calendar days from effective)                                 [green]
7. Appraisal: ordered by lender, no contractual deadline; lender target
   2026-05-28                                                                   [green]
8. Title commitment delivery: per contract para 6, by 2026-06-03                [green]
9. Title objection: 5 days from receipt of commitment + survey                  [green]
10. HOA resale certificate: not applicable, no HOA                              n/a
11. Survey: seller has existing survey from 2014, providing to buyer; T-7 affidavit
    being prepared by seller                                                    [green]
12. Closing date (contract): 2026-06-13                                         [green]
13. Funding + recording: same day expected                                      [green]

Daily status: Day 1. Contract executed. Trackers initialised. No client action required
today. Buyer side is on the clock for option fee + earnest money receipts by Saturday.
```

**Return handoff to `03_client_communication`:**

```
To: 03_client_communication
Case: Marcus & Elena Reyes / 78745 ranch / contract executed
Date: 2026-05-14

## What I just did
Pinned effective date at 2026-05-14 (buyer's agent delivered executed contract at 4:12
PM, acknowledged 4:18 PM). Initialised the deadline tracker with all 13 downstream
deadlines. No items at risk yet.

## What you're getting
- Marcus and Elena need a "we're under contract, here's what happens next" message from
  Diana within 24 hours.
- Suggested content for the message: option period ends 5pm Wednesday May 21 (the
  inspection week); earnest money and option fee due to title/broker by Saturday;
  inspection booked by buyer for Monday May 18; closing scheduled June 13.
- Don't include all 13 deadlines in the client message. Three is the cap. Pick: option
  period end, inspection day, closing date.
- This is the welcome-to-the-process message, not the play-by-play.

## Gaps I couldn't fill
- Whether Marcus and Elena have decided on their Denver coordination yet (rent-back vs
  separate closes). That's outside my scope but the closing-week messaging will need it.

## What I need you to do
Draft Diana's message to Marcus and Elena: contract executed, three key dates, here's
what to expect this week. Voice ref Diana, in-deal register.

## How sure I am
High.
```

---

## Example 2: Marcus & Elena, the amendment ask (option day 5)

**Incoming:** an inbox.md entry forwarded from Marcus on 2026-05-19 (see `03_client_communication/examples.md` Example 2 for the corresponding client-facing draft). Orchestrator routed to `04_`. The buyer submitted TREC 39-9 (Amendment) requesting a $6,500 seller credit at close, citing inspection findings.

**Internal brief produced:**

```
Subject: Marcus & Elena / TREC 39-9 received from buyer / 2026-05-19

Form received: TREC 39-9 (Amendment), dated 2026-05-19, signed by buyer.
Ask: $6,500 seller credit at close, applied to buyer's closing costs.
Stated basis: inspection findings. Galvanized supply lines, original aluminum windows,
water heater (manufacture date 2009).

Status: buyer has NOT terminated. Option period still active (day 5 of 7).

Seller options:
1. Accept as-is. Sign the 39-9 with no changes. Deal proceeds at net $614,500 to seller.
2. Counter. Sign 39-9 with a lower number. Common counters at $3k-$4k for this kind of
   ask on a 1962 ranch with disclosed conditions. Diana's call on the number.
3. Decline. Send back with $0 credit. Buyer then chooses: proceed at original terms, or
   terminate under 38-7 before 5pm Wednesday.

Deadlines:
- Buyer's option period ends 2026-05-21, 5:00 PM CT. After that, buyer cannot terminate
  without cause.
- The 39-9 itself has no contractual deadline for seller response, but practically the
  seller responds before option period ends so buyer can make their terminate-or-proceed
  decision with full information.

Risk flag: HIGH urgency. T-2 days to option period end. If seller responds late, buyer
may terminate "to be safe" rather than wait. Recommend Diana phone call with Marcus and
Elena today, response back to buyer's agent by tomorrow 5 PM.

Form references for the response:
- Counter or accept: sign the existing 39-9 with handwritten or initialed change to the
  credit figure if countering. Or counter via a fresh 39-9.
- Decline: written response, no form required, but a fresh 39-9 with $0 documented is
  cleaner.

What I am NOT advising on: which option to pick, what counter number to use, whether to
involve Marcus and Elena's attorney. Diana's call with the clients.
```

**Return handoff to `03_client_communication`:**

```
To: 03_client_communication
Case: Marcus & Elena Reyes / 78745 ranch / 39-9 amendment received
Date: 2026-05-19

## What I just did
Buyer submitted TREC 39-9 requesting $6,500 seller credit. Option period day 5 of 7.
Three-option framing produced (accept / counter / decline). No advisory on which option;
that's Diana's call with Marcus and Elena.

## What you're getting
- Form: TREC 39-9, not TREC 38-7 (Marcus's forwarded message called it a "termination
  notice" but the form he attached is an Amendment). Worth correcting in the draft.
- Ask: $6,500 credit. Stated basis: galvanized supply, aluminum windows, water heater age.
- Three options for seller: accept, counter, decline. Counter range guidance for Diana's
  own use only ($3k-$4k typical for this profile). Do NOT put a counter number in the
  client-facing message. That number is decided on the call.
- Deadline pressure: option period ends 2026-05-21 5pm. Practical response window is
  tomorrow EOD.

## Gaps I couldn't fill
- None on the form/process side. The Diana-and-clients conversation about which option
  fills the gap.

## What I need you to do
Draft Diana's message to Marcus explaining what the form is, the three options, and
proposing a 5-minute phone call this afternoon to decide. Voice ref Diana, in-deal
register. Do not commit to a counter number in the message. That's a phone-call
decision.

## How sure I am
High on the form mechanics, deadlines, and option set.
```

The corresponding draft is in `03_client_communication/examples.md` Example 2.

---

## Example 3: Marcus & Elena, T-3 days to closing

**Status on 2026-06-10 (closing 2026-06-13):**

```
Daily status: Day 28. T-3 to closing.
- Title commitment delivered 2026-05-22. No objections raised. [green, settled]
- Survey provided (2014 + T-47 affidavit). Accepted by title. [green, settled]
- Appraisal returned at $623k, above contract. [green, settled]
- Buyer financing: conditional approval issued 2026-06-04, clear to close pending final
  employment verification scheduled 2026-06-11. [yellow. Single open item]
- Buyer final walk-through: scheduled 2026-06-12 9 AM. [green]
- Closing Disclosure (CD): delivered to buyer 2026-06-09. 3-business-day delivery
  requirement met. [green]
- Closing: 2026-06-13 11 AM, title company's Westlake office. Marcus signing in person,
  Elena via remote notary. [green]
- Rent-back: seller staying 14 days post-close, $X/day, documented in 39-9 #2 signed
  2026-06-02. [green]

Open items requiring client awareness in next 72 hours:
- Walk-through Friday morning: Marcus and Elena should have the house in delivery
  condition by Thursday night.
- Final clear-to-close pending Wednesday employment verification. Low risk but real.
- Closing day logistics: Marcus arrives 10:45, brings driver's license, no cashier's
  check (seller is receiving funds, not paying).

T-3 escalation: return-handoff to 03_client_communication for closing-week briefing
message.
```

**Return handoff to `03_client_communication`:**

```
To: 03_client_communication
Case: Marcus & Elena Reyes / closing week
Date: 2026-06-10

## What I just did
T-3 days to closing. Reviewed every open and settled item. Two items the clients should
hear about in the next 24 hours: walk-through prep and closing-day logistics. One item
that's a wait-and-see flag for Diana but does not need to go to the clients yet (buyer's
employment verification scheduled Wednesday).

## What you're getting
- Walk-through: Friday 9 AM. Marcus and Elena need to have the house empty of personal
  items and broom-clean by Thursday night. Rent-back possessions are fine in the rent-back
  area; the rest of the house gets handed over Friday.
- Closing: Tuesday 11 AM at title's Westlake office. Marcus in person, Elena remote
  notary. Marcus brings driver's license. They receive funds, no cashier's check needed.
- Rent-back terms reminder: 14 days, $X/day, condition expectations from 39-9 #2.
- Do NOT mention the employment-verification flag to clients. It is a Diana-only watch
  item.

## Gaps I couldn't fill
- None.

## What I need you to do
Draft Diana's "closing week. Here's what to do and when" message to Marcus and Elena.
Voice ref Diana, in-deal register (warmer, more shorthand now. They've worked together
for a month). Length: text is fine and probably best.

## How sure I am
High.
```

This is the loop. `04_` produces facts and deadlines. `03_` produces voice. Together they handle every client touchpoint from contract to keys.
