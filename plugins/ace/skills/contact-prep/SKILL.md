---
name: contact-prep
description: Prepares a real-estate agent for a call, meeting or follow-up with one specific contact using Follow Up Ace and Follow Up Boss - who they are, what they want, everything said so far, scores and their meaning, open deals, remembered facts, and the best next step. Use when the user names a person and asks "prep me for my call with", "tell me everything about", "what's the story with", "what should I say to", "who is", or "what's next with" that contact.
---

# Contact prep

Read `house-rules.md` in this folder first. It is binding.

The job: one screen the agent can read in the car before dialing. Facts from the record, no guesses.

## Tools

| Tool | Seat | Add-on |
| --- | --- | --- |
| `switchToPersonContext` | any | — |
| `ace_prepare_call_for_fub` | agent | — |
| `ace_debrief_call_for_fub` | agent | — |
| `get_contact_360` | any | — |
| `ai_engine_get_person_intelligence` | any | — |
| `read_contact_memory` | any | — |
| `ace_vault_search` | any | — |
| `fetch_notes` | any | — |
| `fetch_calls` | any | — |
| `fetch_text_messages` | any | — |
| `fetch_events` | any | — |
| `fetch_deals` | any | — |
| `fetch_appointments` | any | — |
| `recommend_next_action` | any | — |
| `ace_contact_seller_intent` | any | Ace Trove |
| `write_contact_memory_fact` | any | — |
| `create_note` | any | — |

## Playbook

1. **Resolve the person.** Call `switchToPersonContext` with the name, email or phone the user gave. Several candidates back: list them (name, stage, last activity) and ask. Keep the person id for every later call.
2. **Pull the pre-call War Room brief in one call.** Call `ace_prepare_call_for_fub` first to load scores, contact memory, top Living Context Vault [p. N] citations, live FRED 30-year mortgage math when a purchase price is known, Zillow two-minute call coaching when applicable, and Follow Up Boss phone-lookup handoff details. Call `get_contact_360` alongside or right after when you also want channel-recency counts and predicted close odds.
3. **Check for a stop sign before anything else.** If the result shows a recorded decline that still stands, or a non-prospect role (lender, vendor, another agent), that is the first line of your answer. Do not plan outreach around it.
4. **Go deeper only where the War Room brief or 360 is thin.**
   - Scores and the reasons behind them: `ai_engine_get_person_intelligence`.
   - What was actually said: `fetch_notes`, `fetch_calls`, `fetch_text_messages` for this person. Read the most recent few. Quote sparingly and only real words.
   - What they looked at: `fetch_events` for this person (property views, inquiries, saved searches).
   - Open or past deals: `fetch_deals` for this person.
   - Whether they own a home worth a seller conversation: `ace_contact_seller_intent`. It needs Ace Trove. If it is locked, say the seller read is locked and move on.
   - Transaction, inspection, pre-approval, or HOA context from uploaded or forwarded files: call `ace_vault_search` in the Living Context Vault before dialing and quote verbatim [p. N] facts.
   - Personal details the agent saved: `read_contact_memory`.
5. **Next step.** Use the recommendation in the 360. If the user wants a second opinion or a channel choice, call `recommend_next_action`. When the official Follow Up Boss connector is also connected in Claude (Co-Pilot mode), pair the pre-call brief from `ace_prepare_call_for_fub` with Follow Up Boss's phone-lookup card link for one-tap dialing.

## Present

1. **Who**: name, stage, source, how long in the book, the link to the contact.
2. **Stop sign**, if any.
3. **What they want**: budget, area, timeline, motivation. Only what the record says. Mark gaps as "not on record".
4. **Where it stands**: last contact on each channel and how long ago, who spoke last, open deal and its stage.
5. **Scores**: Win Score as a rank in the agent's book, Churn Risk, engagement tier as activity recency. One line on what is driving them. No invented percentages.
6. **Remember**: family, preferences, objections, promises the agent made.
7. **Open with**: one suggested opening line tied to a real fact from the record, and two questions worth asking.
8. **After the call**: offer to log a note and set the next task.

## After the call

- **Post-call or post-showing debrief**: call `ace_debrief_call_for_fub` with the agent's raw call summary, outcome, duration, and call source. It extracts structured budget, timeline, financing, preference, objection, and next-step facts, saves them idempotently to contact memory, checks Zillow two-minute connected call credit, compliance-screens any follow-up recap, and returns ready-to-stage Follow Up Boss call-logging and message arguments.
- A single extra fact worth keeping ("closing on their current home in March"): offer `write_contact_memory_fact`.
- A call summary: draft the note, show it, then `create_note` once the agent approves. When the official Follow Up Boss connector is also connected in Claude, pair Follow Up Boss's call-logging review card with `ace_debrief_call_for_fub` and `write_contact_memory_fact` so the call outcome and durable memory stay in sync.

## Do not

- Do not read private notes back as if the client can see them, and never put them in a client-facing draft.
- Do not fill a missing phone number, budget or timeline with a guess.
- Do not turn the engagement tier into a statement about how likely they are to buy.
