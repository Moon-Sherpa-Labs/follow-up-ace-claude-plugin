---
description: Triage new leads - who just came in, how long each has waited, who to contact first, and a ready first message.
argument-hint: "[optional time range or source, e.g. today, Zillow]"
---

Triage my new leads with the `new-lead-response` skill, following its playbook and house rules exactly.

Range or source, if I gave one: $ARGUMENTS

Use `fetch_people` for leads created in the range (default: the last 24 hours), then `lead_speed_to_lead_check` on the newest ones and `lead_evaluate` on the top lead. Give me who to respond to now with a first message I can use, then the rest in order. The speed-to-lead plan tool only previews a plan: do not say anyone was enrolled or contacted.
