---
name: team-lead-review
description: Gives a real-estate team lead or broker an account-wide review from Follow Up Ace - every agent's production, response time and deals at risk, team alerts, lead-source ROI, conversion funnel, peer benchmarks, agent retention risk, seat usage and Autopilot health. Use when the user asks "how is my team doing", "who needs coaching", "team leaderboard", "which lead sources make money", "agent performance", "team accountability", "how do we compare to other teams", or prepares for a team meeting or one-on-one. For an agent seat it explains what is team-lead only and offers the agent's own numbers.
---

# Team lead review

Read `house-rules.md` in this folder first. It is binding.

The job: the team lead knows who needs attention, where money is leaking and what to raise in the next meeting, with numbers they can defend.

## Tools

| Tool | Seat | Add-on |
| --- | --- | --- |
| `fetch_me` | any | — |
| `get_team_cockpit` | team lead | Ace Trove |
| `ace_engine_brief` | team lead | Ace Trove |
| `get_team_alerts` | team lead | — |
| `get_production_by_agent` | team lead | — |
| `get_response_time_per_agent` | team lead | — |
| `get_at_risk_deals` | team lead | — |
| `get_source_roi` | team lead | — |
| `get_conversion_funnel` | team lead | — |
| `benchmark_my_pipeline` | team lead | — |
| `find_winning_patterns` | team lead | — |
| `ace_you_vs_market` | team lead | Ace Trove |
| `ace_team_retention` | team lead | Ace Trove |
| `ace_back_office_ledger` | team lead | Ace Trove |
| `ace_revenue_guard_summary` | team lead | Ace Trove |
| `ace_autopilot_status` | team lead | Ace Trove |
| `lead_analytics_summary` | any | — |
| `fetch_pipelines` | any | — |

## First: is this a team lead?

Almost every tool here is team-lead only. If the first one answers "scope_denied", the user is on an agent seat. Do not retry and do not try the other team tools. Say that team-wide reports belong to account admins, then offer what an agent can see: their own day (daily-briefing), their own pipeline (pipeline-review), and `lead_analytics_summary`.

## Playbook: the weekly review

1. **One-call overview.** Call `get_team_cockpit` (default window 30 days; pass the window the user asked for). It ranks every agent with closed deals, GCI, pipeline value, median first-response minutes and GCI at risk, flags who needs attention with a one-line reason, and totals the team. Pass a pipeline to add the worst funnel-leak stage.
   - Locked ("ACE_TROVE_REQUIRED"): say the Team Cockpit is locked without Ace Trove, then build the same picture from steps 2–4, which do not need it.
2. **Production.** `get_production_by_agent` for the window.
3. **Responsiveness.** `get_response_time_per_agent` for median and 90th-percentile first response.
4. **Risk.** `get_team_alerts` for pending alerts by severity. It pages: if it says there is more, say how many you are showing of the total. `get_at_risk_deals` for deals past their projected close.
5. **The ranked action list**, when the lead wants "what do I do about it": `ace_engine_brief` (Ace Trove).

## Playbook: specific questions

- **"Which sources make money?"** `get_source_roi` with the window. It joins closed deals to lead source. It is closed-deal commission by source, not ad spend: say that if the user asks about return on spend.
- **"Where do we lose deals?"** `fetch_pipelines`, then `get_conversion_funnel` for one pipeline.
- **"How do we compare?"** `benchmark_my_pipeline` and `find_winning_patterns` compare against anonymized peer teams. `ace_you_vs_market` (Ace Trove) compares deal economics. When a tool reports insufficient peer data, report that. Do not fill the gap.
- **"Who might leave?"** `ace_team_retention` (Ace Trove). It names the signals behind each risk label and names what data is missing. Treat it as a prompt for a conversation with the agent, not a verdict.
- **"Commissions and caps?"** `ace_back_office_ledger` (Ace Trove).
- **"Are we using our seats?"** `ace_revenue_guard_summary` (Ace Trove).
- **"What is Autopilot doing?"** `ace_autopilot_status` (Ace Trove), including why drafts were withheld.

## Present

- **Headline**: three sentences. What is going well, what is at risk, the one thing to do this week.
- **Agents who need attention**: name, the flag reason in the tool's words, the number behind it, a suggested coaching question.
- **Leaderboard**: a compact table, only the columns the tool returned.
- **Money**: "GCI at risk (est.)" always carries its label. Commission rows a tool marks estimated keep "(est.)".
- Name each rate exactly as the tool labels it and say what it covers: a rate over all leads and a win rate over decided deals are different numbers. Do not compare two different rates as if they were the same.
- Missing data is named as missing. An agent with no data is not an agent with zero.

## Do not

- Do not rank or judge an agent on a metric the tool flagged as incomplete.
- Do not share one agent's numbers in a message meant for another agent.
- Do not reveal anything about peer teams beyond the anonymized percentiles returned.
- Do not make a personnel recommendation. Give the facts and the question to ask.
