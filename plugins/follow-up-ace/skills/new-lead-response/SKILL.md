---
name: new-lead-response
description: Triages new real-estate leads in Follow Up Boss with Follow Up Ace's speed-to-lead playbook - finds leads that just came in, checks how long each has waited, ranks them, drafts the first contact and lays out the follow-up plan. Use when the user asks "any new leads", "who just came in", "check my new Zillow leads", "speed to lead", "which leads haven't been contacted", "how should I respond to this lead", or mentions a new portal inquiry.
---

# New lead response

Read `house-rules.md` in this folder first. It is binding.

The job: the freshest lead gets a real first contact now, and nobody new is left waiting unnoticed. Ace's playbook treats first contact inside 5 minutes as the target and 15 minutes as the outer limit.

## Tools

| Tool | Seat | Add-on |
| --- | --- | --- |
| `fetch_people` | any | — |
| `lead_speed_to_lead_check` | any | — |
| `lead_evaluate` | any | — |
| `lead_qualify` | any | — |
| `enroll_speed_to_lead` | any | — |
| `lead_generate_followup` | any | — |
| `fetch_events` | any | — |
| `scan_message_for_compliance` | any | — |
| `create_task` | any | — |
| `lead_analytics_summary` | any | — |
| `ai_engine_get_speed_to_lead_status` | team lead | — |
| `ace_prepare_call_for_fub` | agent | — |
| `ace_debrief_call_for_fub` | agent | — |

## Playbook

1. **Find what is new.** Call `fetch_people` with a created-after time (default: the last 24 hours; use what the user asks for) sorted by newest. For "not contacted yet", add the contacted filter set to false. If the user named one lead, skip to step 2 with that person.
2. **Clock each one.** For each new lead (start with the newest five), call `lead_speed_to_lead_check`. It returns the lead's age in minutes, whether it is still inside the window, and the immediate action.
3. **Rank.** Inside the window first, newest first. Then the ones outside it, by priority.
4. **Evaluate the top lead.** Call `lead_evaluate`. It classifies priority, picks the first-contact channel, writes a first message and previews the follow-up sequence. `fetch_events` for that person shows the property they asked about: use the real address or listing in the message.
5. **Check the message.** Run `scan_message_for_compliance` on the first-contact text before you show it as ready.
6. **Hand it over.** A call: call `ace_prepare_call_for_fub` for the pre-call War Room brief (live mortgage snapshot, Vault context, and opening discovery questions) — and for Zillow portal leads, highlight Zillow's two-minute live call threshold so the agent dials immediately when inside that window. A text: Ace does not send texts; if the official Follow Up Boss connector is connected in Claude (Co-Pilot mode), stage the compliance-checked first-touch text into Follow Up Boss's message-drafting review card for the agent to review and click Send, or otherwise give the text for the agent to send from their phone or Follow Up Boss. An email: follow the draft-follow-up skill to send after approval (or stage into Follow Up Boss's review card when preferred).
7. **Lay out what comes next.** `enroll_speed_to_lead` builds the 10-day plan for that lead and source. Despite its name it only **previews** a plan: nothing is enrolled, scheduled or sent. Say that. Offer to create the first follow-up task with `create_task` once the agent agrees.
8. **After the first conversation**, call `ace_debrief_call_for_fub` to extract structured facts, save durable memory, verify whether a Zillow connected call met the two-minute threshold, and prepare Follow Up Boss call-log and recap arguments, or run `lead_qualify` to score budget, authority, need, timeline and motivation from what was learned.

## Team leads

`ai_engine_get_speed_to_lead_status` reads one contact's tracked response record, and `lead_analytics_summary` with the speed-to-lead metric shows the team's average first-response time and the share inside the 5-minute target. An agent seat that gets "scope_denied" on the first should use `lead_speed_to_lead_check` instead.

## Present

- **Respond now**: name, source, minutes waiting, what they asked about, the channel and the ready-to-use first message.
- **Next in line**: the rest, one line each.
- **Missed the window**: say so without drama and give the recovery move.
- If no new leads came back, say there are none in that time range and name the range. If the read failed, say it failed.

## Do not

- Do not say a lead "was contacted" or "was enrolled". Only the agent's real call, text or email counts, and the plan tool only previews.
- Do not use a deprecated tool whose name starts with "zillow". The lead tools above cover every portal.
- Do not write a first message that mentions anything about the person beyond what they submitted.
