# inbox.md

The front door. One file. Every inbound thing the team gets (a referral text, a Zillow lead form, a voicemail transcript, a forwarded email, a question from a past client) gets pasted in here first.

Nobody on the team pre-routes. You don't have to guess whether it's a research request or a contract question. You paste, then you open a Claude chat with `00_orchestrator/` loaded and say "read inbox.md, latest entry, route it." The orchestrator decides.

This is the answer to the "who responds first depends on who saw the notification" problem. Now the answer is: whoever has thirty seconds to paste it. The orchestrator handles the rest.

---

## How to paste an entry

Copy this block, fill it in, append it to the bottom of this file. Newest at the bottom. Don't delete old entries. They're the audit trail.

```
---

### [YYYY-MM-DD HH:MM]: short subject line

- **Channel:** (text / call / email / Zillow / referral / walk-in / other)
- **Received by:** (which agent on Diana's team saw it first)
- **From:** (name + how we know them, if we know)
- **Context line (optional):** one line of stuff the message doesn't carry. Past relationship, urgency cue, what the sender doesn't know you know

**Raw:**
> Paste the actual message here, verbatim. If it was a call, paste your notes. Don't clean it up. Don't summarise. The orchestrator wants the raw text.
```

Rules of the road:

- One entry per inbound. If the same prospect texts three times in an hour, that's one entry with three messages stacked under "Raw."
- Don't edit other people's entries. Add a new one if something changed.
- If you don't know who they are, say so in "From." "Unknown. First contact" is a valid value.
- If the raw text has names, addresses, phone numbers, leave them in. The orchestrator needs them.

---

## Worked examples

The two entries below are real-shaped examples from a current case (Marcus & Elena Reyes). They stay in this file as the reference for the team. Real entries get appended after.

---

### [2026-05-04 09:12]: Anita Park referral, Marcus & Elena, 78745 ranch

- **Channel:** text to Diana's cell
- **Received by:** Diana
- **From:** Anita Park (past buyer client, closed on Mueller bungalow in 2023)
- **Context line:** Anita is a strong referral source. Three closings from her circle already. She doesn't refer lightly.

**Raw:**
> Hey D, hope you're well. Sending you Marcus & Elena Reyes. They're old friends from Marcus's grad school days. They're on the 1962 ranch off Wilson in 78745, lived there 11 years. Marcus is taking a job in Denver, starts in October. They're thinking about selling, but they're not committed. They want to know what it's worth before they decide. Elena said September-ish if they go. They asked me who I used and I told them you. Marcus's number is 512-555-0143. He said text is fine, he's slammed at work. Tell him I sent you.

---

### [2026-05-04 17:48]: Marcus Reyes reply, photos attached

- **Channel:** text
- **Received by:** Diana
- **From:** Marcus Reyes (just introduced via Anita this morning)
- **Context line:** Diana texted Marcus around 11am: "Hi Marcus, Diana here, Anita's friend. Heard you're thinking about a possible September move. Happy to put eyes on the house and run real numbers when you're ready. No rush." This is his reply.

**Raw:**
> Thanks Diana. Yeah we're definitely just exploring. Elena's the cautious one and she wants to see comps before we tell anyone at work. House is 1962, 3/2, about 1,540 sqft, original hardwoods under the carpet in the bedrooms, kitchen redone in 2019. We've been here 11 years. We had a plumber out last year for a slab leak by the water heater. He mentioned the supply lines are galvanized and "on borrowed time" but we haven't done anything about it. Sending photos.
>
> Also. If we list, we'd need to time it with a Denver purchase. Not sure how that works with two houses. We'd want to hear how other people have done it.

---

(append new entries below this line)
