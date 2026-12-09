---
name: pipeline-review
description: Reviews a real-estate deal pipeline in Follow Up Boss with Follow Up Ace - grades every active deal, finds the stalled and at-risk ones, forecasts a specific deal, and turns the findings into next actions. Use when the user asks "review my pipeline", "which deals are slipping", "what's stuck", "how likely is this deal to close", "what's closing this month", "pipeline health check", or wants a weekly deal review.
---

# Pipeline review

Read `house-rules.md` in this folder first. It is binding.

The job: the agent leaves with a short list of deals that need a move this week and the move for each.

## Tools

| Tool | Seat | Add-on |
| --- | --- | --- |
| `fetch_pipelines` | any | — |
| `bulk_grade_pipeline` | any | — |
| `fetch_deals` | any | — |
| `fetch_deal_by_id` | any | — |
| `predict_close_probability` | any | — |
| `create_task` | any | — |
| `get_at_risk_deals` | team lead | — |
| `get_pipeline_value_by_stage` | team lead | — |
| `get_milestones_this_week` | team lead | — |
| `get_conversion_funnel` | team lead | — |
| `ai_engine_get_revenue_at_risk` | team lead | — |
| `ai_engine_get_pipeline_movement` | team lead | — |

## Playbook for an agent's own pipeline

1. **Pick the pipeline.** Call `fetch_pipelines`. One pipeline: use it. Several (buyers, sellers, rentals): ask which, or review each in turn.
2. **Grade everything in one call.** Call `bulk_grade_pipeline` for that pipeline. It scores every active deal the agent can see from stage, days in stage and recent activity, and buckets each as hot, warm, stalled or cold. It is rule-based: say "graded", not "predicted".
3. **Look closer at what matters.** For the stalled deals with the most at stake, and any deal the user names, call `predict_close_probability`. It returns a probability, its own confidence, the expected window, blockers and recommended actions. Quote the confidence with the number. Do not run it on every deal.
4. **Check dates.** `fetch_deals` gives projected close dates. A deal past its projected close date and not closed is slipping: say how many days.
5. **Turn findings into moves.** For each deal that needs one, name the move and offer to create the task with `create_task` after the agent agrees.

## Playbook for a team lead

Start with the account-wide reads, then drill in.

1. `get_at_risk_deals` — every active deal past its projected close date, worst first, with the agent on it. Pass an agent to narrow it.
2. `get_pipeline_value_by_stage` — value and count by stage, with average days in stage. This shows where deals pile up.
3. `get_milestones_this_week` — earnest money, due diligence, walkthroughs and possession dates in the next seven days.
4. `ai_engine_get_pipeline_movement` — what advanced, what went backwards and what went quiet.
5. `get_conversion_funnel` for one pipeline when the question is where deals are lost.
6. `ai_engine_get_revenue_at_risk` for the GCI at risk. Always written "GCI at risk (est.)".

An agent seat calling these gets a "scope_denied" refusal. Fall back to the agent playbook above and say the account-wide view belongs to their team lead.

## Present

- **Needs a move this week**: deal, client, stage, days in stage or days overdue, the one move.
- **On track**: a count and the two or three closest to closing.
- **Cold**: deals to close out or revive. Ask before suggesting a stage change.
- Money: price and commission as recorded on the deal. Anything a tool marks as estimated gets "(est.)".
- Use the labels the tools use, and say what a rate covers (all leads, or decided deals) when you quote one.

## Do not

- Do not move a stage, change a price or close a deal without showing the change and getting a yes.
- Do not present a rule-based grade as a forecast.
- Do not total commission across deals with missing commission values without saying how many were missing.
