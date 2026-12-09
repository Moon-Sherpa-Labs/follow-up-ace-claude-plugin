---
description: Team-lead review - every agent's production, response time and deals at risk, team alerts, lead-source ROI and who needs coaching. Team leads only.
argument-hint: "[optional window or question, e.g. 90d, source ROI, retention]"
---

Run a team review with the `team-lead-review` skill, following its playbook and house rules exactly.

Window or question, if I gave one: $ARGUMENTS

Start with `get_team_cockpit`. If it is locked without Ace Trove, build the picture from `get_production_by_agent`, `get_response_time_per_agent`, `get_team_alerts` and `get_at_risk_deals`. If the first team tool answers that it is not available to my seat, I am on an agent seat: say team reports belong to account admins and offer my own numbers.
