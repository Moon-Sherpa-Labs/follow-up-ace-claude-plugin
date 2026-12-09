---
name: daily-briefing
description: Builds a real-estate agent's start-of-day plan from Follow Up Ace and Follow Up Boss - who to call first and why, pending alerts, today's appointments and tasks, and deals that need attention. Use when the user asks "what should I do today", "who do I call first", "morning briefing", "what's urgent", "catch me up on my CRM", or starts a work session with no specific contact in mind.
---

# Daily briefing

Read `house-rules.md` in this folder first. It is binding.

The job: in under a minute of reading, the agent knows the three to five things that matter today and can start on the first one.

## Tools

| Tool | Seat | Add-on |
| --- | --- | --- |
| `ace_memory_recall` | agent | — |
| `ace_morning_blitz_for_fub` | agent | — |
| `run_morning_triage` | any | — |
| `get_now_view` | agent | — |
| `get_agent_alerts` | agent | — |
| `daily_brief_get` | agent | — |
| `get_appointment_debriefs` | agent | — |
| `fetch_appointments` | any | — |
| `fetch_tasks` | any | — |
| `get_notification_opportunities` | any | — |
| `acknowledge_agent_alert` | agent | — |
| `ace_engine_brief` | team lead | Ace Trove |

## Playbook

1. **Load context once.** Call `ace_memory_recall`. It returns the agent's name, market, voice and today's event digest. Do not repeat it later in the session.
2. **Get the ranked list (and Co-Pilot morning blitz when paired with Follow Up Boss).** When the official Follow Up Boss connector is connected in Claude or the agent asks for a morning call/outreach blitz, call `ace_morning_blitz_for_fub` to build a Collision-Firewall- and Compliance-screened action queue alongside Ace Smart Lists and revival guidance. Also call `get_now_view` for the same NOW list the agent sees inside Follow Up Boss: real contacts, each with the reason it surfaced and the rule that fired.
   - Rows returned: these are the people to work, in this order.
   - Empty and not degraded: the agent is caught up. Say so plainly. Do not invent rows.
   - Empty and degraded: the queue could not be computed. Say that, name the rule errors it lists, and continue with steps 3 and 4.
3. **Get the triage and the alerts, together.** Call `run_morning_triage` and `get_agent_alerts` (pending). Triage gives a headline, the top three actions and the deals and milestones behind them. Alerts are contacts waiting on a reply, stale contacts and slip warnings, most severe first.
4. **Fill in the calendar only if steps 1–3 did not cover it.** `daily_brief_get` returns today's brief with tasks, appointments and pipeline changes. If the user wants the raw lists, use `fetch_appointments` and `fetch_tasks` for today. `get_appointment_debriefs` lists appointments still waiting on an outcome note.
5. **Merge, do not concatenate.** A person who appears in the NOW list, an alert and the triage is one line, with the strongest reason first.

## Present

- **Do these first** (up to five people): name, the reason in the tool's words, one suggested next step, the link from the result. If a Zillow portal lead just arrived, call out Zillow's two-minute live call threshold so the agent dials first.
- **On your calendar today**: appointments and tasks due, in time order.
- **Deals to watch**: only what the triage returned. Money a tool marks as estimated is written "(est.)".
- **Loose ends**: pending debriefs and anything that failed to load.
- Close with two offers at most: prep the first call (the contact-prep skill) or draft the first message (the draft-follow-up skill, staging into Follow Up Boss's review card after compliance review when the official Follow Up Boss connector is connected).

## Team leads

If the user is a team lead asking about the whole team, `ace_engine_brief` gives the account-wide ranked action list (team-lead tool, needs Ace Trove). Report team totals; do not rank or score individual agents.

## Do not

- Do not call an alert handled. Only use `acknowledge_agent_alert` after the agent says they acted on it.
- Do not pad the list to look busy. Three real items beat ten weak ones.
- Do not describe a failed read as a quiet day.
