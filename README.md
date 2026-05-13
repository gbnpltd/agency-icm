# agency-icm

A markdown-only operating system for a small real estate team. Five specialist contexts, one inbox, one handoff shape. Plain English. No software to install.

Built for Diana's 4-person boutique team in Austin. Designed so the newest hire can run a real case on day one.

Repo: `https://github.com/gbnpltd/agency-icm`

---

## What this is

A folder system, not software. Five specialist contexts your team uses in sequence on every case. Claude is the runtime. You point Claude at one folder at a time and Claude becomes that specialist for a chat. Your team is the operator. You paste inbound into `inbox.md`, you move briefings between specialist chats, and you press send.

There's no message bus. No scheduler. No tool calls. No agents running autonomously while you sleep. There are 22 markdown files and a workflow that fits in your head by Friday.

---

## What problem it solves

Diana's brief named three pains. Each one gets a folder.

**"Who responds first depends on who saw the notification."** Now it doesn't. Whoever sees an inbound first pastes it into `inbox.md`, the one front door. `00_orchestrator/` routes from there. No more first-touch lottery.

**"The agent doing property research rebuilds the wheel every time."** Now they don't. `02_property_research/` has the shape, the source priority, and the "what they didn't ask but should know" section that turns a comp pull into senior-agent work. Every brief looks like every other brief.

**"My newest agent Slacks me at 11pm asking which document needs to go where."** Now she doesn't. `04_transaction_coordinator/` knows the TREC forms, the deadlines, the effective-date gotcha. It produces a daily one-line status on every live deal and escalates to Diana when something needs her attention. The newest agent reads the tracker, not Slack.

---

## How it works in one paragraph

A new thing happens: a referral text, a Zillow lead, a contract amendment from a buyer's agent. Whoever sees it pastes it into `inbox.md`. Whoever has 30 seconds opens a Claude chat with `00_orchestrator/` loaded and asks Claude to route the newest entry. Claude reads the orchestrator's rules and produces a handoff briefing pointed at one of four specialists. The team member opens a new Claude chat with that specialist loaded, pastes the briefing in, and gets the specialist's output (a qualified lead, a research brief, a draft message, a deadline tracker update). When the output triggers another specialist (almost every output does), the briefing flows on. Diana's team is the bus. Claude is the worker.

---

## One diagram

```
                       ┌─────────────┐
   inbound things ──▶  │  inbox.md   │  ◀── one front door
                       └──────┬──────┘
                              │
                              ▼
                  ┌────────────────────────┐
                  │  00_orchestrator       │  ◀── routes by rules.md table
                  └─────┬──────┬───────────┘
                        │      │
            ┌───────────┘      └──────────────┐
            ▼                                 ▼
  ┌────────────────────┐            ┌─────────────────────────┐
  │ 01_lead_qualifier  │            │ 02_property_research    │
  └─────────┬──────────┘            └────────────┬────────────┘
            │                                    │
            └──────────────┬─────────────────────┘
                           ▼
              ┌──────────────────────────┐
              │ 03_client_communication  │ ◀──┐
              │  (drafts, never sends)   │    │  return handoffs on every
              └──────────┬───────────────┘    │  client touch on a live deal
                         │                    │
                         ▼                    │
            ┌────────────────────────────┐    │
            │ 04_transaction_coordinator │ ───┘
            │  (TREC forms, deadlines)   │
            └────────────────────────────┘
```

Five folders. Six possible doors per case. The five-section handoff is how they talk.

---

## The handoff shape

Every briefing between folders uses these five sections. Plain English. No JSON. No version numbers.

```markdown
## What I just did
One paragraph. What this specialist accomplished on this case.

## What you're getting
Short bullets. The structured facts the next specialist needs. Unknown fields are written
out. "Budget: unknown, prospect didn't say."

## Gaps I couldn't fill
Bullets. Things the next specialist (or the human) needs to chase. Empty list is fine.

## What I need you to do
One sentence. The next move in plain English.

## How sure I am
High / Medium / Low. One sentence on why.
```

Five sections. Every handoff. Diana's newest hire learns it once.

When a specialist receives a briefing that's missing facts it needs, it stops and **returns** the handoff (same five-section shape, pointed back at the sender) with `What I need you to do: "Go back and fill these gaps before I can work."` That's the whole protocol.

---

## Try the smallest version first

Before you read 22 files, run the pattern with three. Ten minutes.

Make a folder called `demo/` with two subfolders and one file:

```
demo/
├── inbox.md
├── 00_orchestrator/
│   └── identity.md
└── 01_lead_qualifier/
    └── identity.md
```

In `00_orchestrator/identity.md` paste:

```
I am the dispatcher. I read inbox.md and produce one five-section handoff
briefing pointed at one specialist (01_lead_qualifier, 02_property_research,
03_client_communication, or 04_transaction_coordinator). I never do
specialist work. New prospects route to 01_lead_qualifier.
```

In `01_lead_qualifier/identity.md` paste:

```
I qualify new prospects. I read the orchestrator's briefing and capture
intent (buy/sell/both), budget, timeline, location, constraints, prior
relationship. I name gaps in plain English. I never draft replies or pull
research. I produce one five-section handoff briefing pointed at
03_client_communication.
```

In `inbox.md` paste one fake entry:

```
Received: 2026-05-13
Channel: text to Diana
Received by: Diana
Raw: "Hi Diana, this is Mike Chen. Anita Park gave me your number. My wife and I
are thinking about selling our place in 78745 in the next few months. Want to
talk?"
Context: cold-ish referral, no prior thread.
```

Open Claude. Attach the `demo/` folder. Say:

> Act as 00_orchestrator. Read inbox.md. Produce the handoff briefing to the right specialist. Then act as 01_lead_qualifier and read your own briefing. Produce your handoff. Show both briefings.

You'll get two briefings back. Both in the five-section shape. One routes, one qualifies, both name their gaps, neither invents facts. The second one will hand off to `03_client_communication`, which isn't in your demo folder yet, and that's fine. You've seen the pattern.

The full 22-file repo just adds three more specialists, the routing decision table, worked examples per specialist, the TREC bits, and the audit-note discipline on drafts. The shape you just ran is the shape that runs every case.

When the demo feels real, do the four-hour onboarding below for real.

---

## Your first day on this system

You're new. It's Tuesday. Diana handed you this repo, said "you're operational tomorrow," and went into a listing appointment. Here's how the day goes.

### Hour 1: read these four files, in this order

1. `README.md` (you're here)
2. `inbox.md`. The front door file. Read the template and the two worked entries.
3. `00_orchestrator/identity.md`. What the dispatcher is and isn't.
4. `00_orchestrator/rules.md`. The routing decision table.

That's it for now. About 25 minutes of reading. Don't try to read all 22 files this morning. The specialists' files you'll read inline when you need them.

### Hour 2: set up Claude

You need a Claude Project (Claude desktop, claude.ai web app, or whatever your team is using). Five projects, actually, one per specialist folder. Or one project with role-switching. Both work. The Diana team standardised on five Projects, one each.

For each project:
1. Create it. Name it after the folder (e.g., `agency-icm: 00_orchestrator`).
2. Attach the four files from that folder as project knowledge (`identity.md`, `rules.md`, `examples.md`, `handoff.md`).
3. For `00_orchestrator`, also attach `inbox.md` so the orchestrator can read it.
4. In the project instructions, paste: "You are the specialist defined in the attached files. Stay in role. Apply the rules. Produce output in the handoff shape."

While you're at it: Diana has a `voice/` folder in the team's Drive with one or two voice samples per agent (`voice/diana.md`, `voice/sara.md`, etc.). Attach the relevant voice files to the `03_client_communication` project. Without those, `03_` refuses to draft, on purpose.

That's the whole setup. Total time: 20 minutes.

### Hour 3: run a real case end to end

Marcus & Elena Reyes just texted Diana through Anita Park. Diana already replied with a quick hello and forwarded the thread to the team. You're going to run it.

**Step 1.** Open `inbox.md`. Paste two entries: the original Anita referral text and Marcus's substantive reply. The format is at the top of the file. Both example entries are already in there from previous training, so you can mirror them. Save.

**Step 2.** Open the `00_orchestrator` Claude project. New chat. Say: "Read inbox.md, route the two most recent entries on the Marcus & Elena case."

The orchestrator will produce a five-section briefing pointed at `01_lead_qualifier`. It'll look like the briefing in `00_orchestrator/examples.md` Example 1. Read it. Notice it has a short "What I just did," a bullet list of facts, three named gaps, one sentence of next step, and a "How sure I am" line. That's every handoff you'll see today.

**Step 3.** Copy the briefing. Open the `01_lead_qualifier` Claude project. New chat. Paste the briefing. Say: "Qualify this lead." The qualifier will produce a longer briefing pointed at `03_client_communication`. Same five-section shape, more detail in "What you're getting." Read it. Notice it names Elena (Marcus's wife, the cautious one). Notice it doesn't draft anything for Marcus. Notice it lists what's unknown. Things like `budget: unknown, needs research` and `unknown, needs follow-up question` for several other items. That's the qualifier doing its job right.

**Step 4.** Copy the qualifier's briefing. Open `03_client_communication`. Paste. Say: "Draft Diana's substantive reply."

`03_` will produce a text-message draft in Diana's voice (warm-blunt, lightly sarcastic, lowercase starts, em dashes ok). It'll have an audit note at the bottom that names the voice ref used and the situation pattern matched. It'll be under five lines.

**Step 5.** Read the draft. Send it to Diana on Slack for her to review and send. Do not send the draft directly to Marcus. The reviewer is always human.

Total elapsed time: about 35 minutes including Claude latency. You just ran a real referral end to end on a system you read for the first time two hours ago. That's the test the brief was asking for.

### Hour 4: read the example files for the three specialists you touched

Now that you've seen the shape live, the examples will make more sense.

1. `00_orchestrator/examples.md`. The three routing decisions.
2. `01_lead_qualifier/examples.md`. Marcus (the one you just did), a Zillow cold lead, and a known past client surfacing.
3. `03_client_communication/examples.md`. Marcus first reply (the one Diana just sent), the option-period amendment reply, and a Sara-voice tour debrief.

About 30 minutes. By the end you'll know the shape of Diana's voice, Sara's voice, and the situation patterns you'll see again next week.

### Afternoon: handle real inbox traffic

For the rest of the day, every new inbound goes through the same five-step flow you just ran. By 5pm you'll have done it five times and the muscle memory will be there. If you hit a case shape that's not in `examples.md`, write a one-paragraph note for Diana. That's a candidate new pattern to add.

Tomorrow you'll see `02_property_research` and `04_transaction_coordinator` in real cases. Same shape. Same handoff. Same workflow.

The "operational in a day" test passes.

---

## A typical request, end to end

Here's the Marcus & Elena thread from Anita's first text to the day Marcus signs at the title company. Every transition between specialists is named. Every return handoff is named. This is what a full case looks like.

**Day 1 (Monday).** Anita Park texts Diana: "Sending you Marcus & Elena Reyes." Diana pastes the text into `inbox.md`. Diana also sends Marcus a quick hello text from her phone. That's a human-side reach-out, not a system action.

**Day 1 (Monday afternoon).** Marcus replies with photos and substantive detail (1962 ranch, kitchen redo 2019, plumber flagged galvanized supply lines, Denver move, two-house coordination question). The team pastes the reply into `inbox.md` as a second entry.

**Day 1 (evening).** Sara (Diana's senior agent) opens the `00_orchestrator` Claude chat, says "route the new entries on Marcus & Elena." Orchestrator routes to `01_lead_qualifier` per rule #4 (new prospect, no prior relationship in records). Output: a clean briefing with Marcus's name, Elena's name, intent (sell exploratory), property, timeline (September-ish), constraints (Denver coordination, Elena's comp-first posture, galvanized supply disclosure), and named gaps (Elena's contact, mortgage situation, other agents).

**Day 2 (Tuesday morning).** Sara takes the qualifier brief into `03_client_communication`. Output: a five-line text in Diana's voice that acknowledges the galvanized issue without panic, names the two-house Denver coordination as a meeting topic, and proposes a morning home visit. Diana reviews, sends from her phone.

**Day 3 (Wednesday).** Marcus replies: "Thursday 9 AM works. Elena will be home." No system action needed. Diana adds it to her calendar.

**Day 5 (Friday morning).** Diana visits the house, sees it in person, takes notes. Back at the office she pastes her walk notes into the `02_property_research` Claude project and asks for a pricing brief aimed at a September listing. Output: anchor comp (a neighboring 1958 ranch closed last month at $618k), four supporting comps, a defensible range ($605k-$635k as-is), property-specific risks (galvanized, aluminum windows, slab leak history, unknown roof age), and a five-bullet "What this seller should know that they didn't ask about" section covering the rent-back option, pre-list inspection trade-off, option-period reality, off-market pricing privacy, and capital gains math.

**Day 5 (Friday afternoon).** `02_` hands to `03_client_communication`. Sara drafts Diana's follow-up message in `03_`: "Here's the range, here's what I think we should talk through next week, here's the rent-back-vs-double-close question with my honest take." Diana reviews, sends.

**Day 8 (Monday next week).** Diana has a 30-minute call with Marcus and Elena. Decisions made: list in late August at $635k testing the upper end, do not do pre-list inspection, plan for rent-back at close.

**Day 14.** Listing goes live. (System action: `04_transaction_coordinator` is not yet involved. This is pre-contract.)

**Day 16.** Offer comes in at $621k, 7-day option, $300 option fee, $6,210 earnest money. Marcus and Elena accept after a short counter exchange. Buyer's agent sends executed contract Thursday 4:12 PM, Diana acks 4:18 PM.

**Day 16 (Thursday evening).** Diana pastes the executed contract notification into `inbox.md`. Orchestrator routes to `04_transaction_coordinator` per rule #1 (executed contract). `04_` pins effective date at 2026-05-14, initialises the deadline tracker with 13 rows, returns a handoff to `03_client_communication` for the "we're under contract, here's what happens this week" message. Sara drafts in Diana's voice, three deadlines named (option period end, inspection day, closing date), Diana reviews and sends.

**Day 21 (option period day 5).** Buyer submits TREC 39-9 Amendment requesting $6,500 seller credit citing inspection findings. Marcus forwards to Diana with "what does this mean?" and misreads the form as a termination notice. The team pastes Marcus's forward into `inbox.md`. Orchestrator routes to `04_`. `04_` produces internal brief: form is 39-9 (not 38-7), three seller options (accept / counter / decline), deadline pressure (T-2 to option period end), counter range guidance for Diana's eyes only. `04_` returns handoff to `03_`. Sara drafts Diana's reply to Marcus correcting the form misread, naming the three options, proposing a 5-minute call. Diana reviews and sends.

**Day 21 (evening).** Diana, Marcus, Elena talk. Decision: counter at $3,500. `03_` drafts the response document (the 39-9 counter going to buyer's agent, a separate draft in transactional voice, not personal voice). Diana reviews and sends.

**Day 22.** Buyer accepts the $3,500 counter. New 39-9 signed. Status update goes from `04_` to `03_` to Diana's clients ("we're good, closing on schedule").

**Days 22-30.** Title commitment delivered, no objections. Appraisal returned at $623k (above contract). Buyer financing tracks toward clear-to-close. `04_` produces a one-line daily status on every business day. No client-facing messages this week.

**Day 28 (T-3 to closing).** `04_` escalates to `03_` for closing-week briefing. Sara drafts Diana's "here's how Friday and Tuesday go" message covering walk-through prep and closing-day logistics. Diana reviews and sends.

**Day 30 (Friday).** Final walk-through. No issues.

**Day 33 (Tuesday).** Closing at title's Westlake office. Marcus signs in person, Elena via remote notary. Funds wire, deed records. Marcus and Elena rent-back for 14 days.

**Day 33 (Tuesday afternoon).** `04_` produces the closing memo: final dates, terms, document index, the rent-back end date 14 days out. Case moves to Diana's closed-deal archive.

**Day 47.** Rent-back ends. Keys handed at the door. `04_` produces a one-line post-rent-back close-out memo. Case fully closed.

End to end: 47 days, six client-facing messages, 13 deadlines tracked, four specialists touched, the loop between `04_` and `03_` running the whole back half. Every transition explicit. Every handoff in five-section shape. Every draft auditable.

---

## Setup before dropping this into Claude

Three steps, in order. Total time: about 25 minutes.

**Step 1. Clone the repo.** `git clone https://github.com/gbnpltd/agency-icm.git`. Or download the ZIP from GitHub. Either works.

**Step 2. Attach the folders to Claude Projects (or your team's equivalent).** Create five Projects, one per specialist folder. Attach each folder's four files. Add the project instruction: "You are the specialist defined in the attached files. Stay in role. Apply the rules. Produce output in the handoff shape." For `00_orchestrator`, also attach `inbox.md`.

If your team uses one Claude chat with role-switching instead of five Projects, that works too. At the top of the chat, paste the four files of whichever specialist you're using and say "you are this specialist now, ignore the prior role." Slightly more friction. Same result.

**Step 3. Capture one voice sample per agent.** Add a `voice/` folder to your team's Drive (or wherever) with one file per agent (`voice/diana.md`, `voice/sara.md`, etc.). Each file contains: one or two real messages that agent sent recently, plus a sentence about what makes them sound like themselves ("Diana opens texts lowercase, uses em dashes, never says 'hope this finds you well,' is comfortable saying 'I don't know yet'"). Attach the voice files to the `03_client_communication` Project.

Without voice samples, `03_` refuses to draft. That's by design. The system would rather produce no draft than a draft that doesn't sound like the agent.

---

## Customising for your team and locale

Three things are team-specific. Three things are locale-specific. The rest is portable.

**Team-specific (you'll change these):**

- **Voice samples** in `voice/<agent>.md`. One per agent. Lives in your team's Drive, not in this repo.
- **Routing edge cases** in `00_orchestrator/rules.md`. The decision table is a living document. Add rows when you see a case the table doesn't cover.
- **Situation patterns** in `03_client_communication/examples.md`. Add new patterns as you see new situations. Diana's team adds about one per month.

**Locale-specific (Austin / Texas / TREC):**

- **TREC form references** throughout `04_transaction_coordinator/`. If you're not in Texas, swap these for your state's standard forms.
- **The "didn't ask but should know" texture** in `02_property_research/examples.md` (galvanized supply on 60s ranches, pier-and-beam on pre-1960s east-side blocks, flood-plain on creek-adjacent lots). If you're in Phoenix or Cleveland or Boston, the texture is different. Same section, different content.
- **The local market context** in `01_lead_qualifier/examples.md` (78704 vs 78745 vs 78741 pricing bands). Swap for your market's zips.

**Portable (everyone uses as-is):**

- The five-section handoff shape.
- The orchestrator's job and the rules-based routing approach.
- The qualifier's "gaps as first-class output" rule.
- The research specialist's "what they didn't ask but should know" section.
- The `03_` <-> `04_` return-handoff loop.
- The audit-note pattern on every draft.

---

## What this system does NOT do, and why

A thoughtful builder would have added these. We deliberately didn't. Each gets one sentence of reason.

- **No JSON envelopes on handoffs.** The handoff is markdown the team has to trust in Slack at 11pm; JSON is a tax with no benefit when Claude parses plain English equally well.
- **No `cases/` folder.** Case state lives wherever Diana already keeps it (Drive, the CRM, Notion); we don't make her duplicate her system of record.
- **No `voice/` folder shipped in this repo.** Voice samples belong to the team, not to a public template; the README's setup step is where they get added on Day 2.
- **No `INTAKE.md` metaphor.** The front-door file is `inbox.md`, the word every member of Diana's team already uses for "the thing inbound things land in."
- **No autonomous agent runtime.** No scheduler, no event loop, no tool calls; Diana's team is the bus and Claude is the worker, which is honest about what this is and lets the system work without ops.
- **No CRM, Drive, or Slack integration.** The drafts get copy-pasted; that's a feature, not a bug. Every message gets a human-in-the-loop review before it goes out.
- **No "back-handoff" name.** When a specialist sends work back up the chain, the term is "return handoff", same five-section shape pointed the other way. The protocol is symmetric on purpose.
- **No HANDOFF_SCHEMA.md at the root.** The contract lives inside each `handoff.md` so every specialist owns its own incoming and outgoing requirements; centralising the schema would invite drift.

These are choices, not omissions. If your team needs the runtime, that's a Week 5 build.

---

## What's actually in the repo

```
agency-system/
├── README.md                          (you're here)
├── inbox.md                           (the one front door)
├── 00_orchestrator/
│   ├── identity.md
│   ├── rules.md                       (routing decision table)
│   ├── examples.md                    (three worked routings)
│   └── handoff.md
├── 01_lead_qualifier/
│   ├── identity.md
│   ├── rules.md
│   ├── examples.md                    (Marcus / Zillow / past client)
│   └── handoff.md
├── 02_property_research/
│   ├── identity.md
│   ├── rules.md
│   ├── examples.md                    (78745 ranch / 78704 buyer / thin-data bounce)
│   └── handoff.md
├── 03_client_communication/
│   ├── identity.md
│   ├── rules.md                       (channel rules, audit-note format)
│   ├── examples.md                    (Marcus first reply / amendment reply / tour debrief)
│   └── handoff.md
└── 04_transaction_coordinator/
    ├── identity.md
    ├── rules.md                       (TREC forms, deadline tracker, escalation rules)
    ├── examples.md                    (contract executed / 39-9 amendment / closing week)
    └── handoff.md
```

22 files. No code. No dependencies.

---

## What I'd add next week

A thin Claude Agent SDK runner (about 200 lines of Python) that watches `inbox.md` for new pastes, routes via the orchestrator's rules, calls each specialist as a sub-agent with that folder's files as context, writes each briefing to a `cases/CASE-YYYY-NNNN.md` audit log, and pauses for human approval at the `03_client_communication` send step. Same folders. Same briefings. Automated handoffs.

The folders stay the contract. The runner is just the bus. Diana's team would press send 6-10 times per deal instead of pasting between Claude projects. The voice-review and human-in-the-loop send steps stay non-negotiable.

That's a Week 5 build. This week, the folders and the human-as-bus run real cases end to end. Operational in a day. That was the test.
