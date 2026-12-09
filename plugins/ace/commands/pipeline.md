---
description: Review your deal pipeline - every active deal graded, the stalled and slipping ones called out, and the next move for each.
argument-hint: "[optional pipeline name or deal name]"
---

Review my pipeline with the `pipeline-review` skill, following its playbook and house rules exactly.

Scope, if I gave one: $ARGUMENTS

Call `fetch_pipelines`, then `bulk_grade_pipeline` for the pipeline in scope. Run `predict_close_probability` only on the stalled deals with the most at stake or a deal I named. Give me the deals that need a move this week, with the move. If I am a team lead and ask for the whole team, use the account-wide reads in the skill.
