---
description: Contract-to-close status - open transactions, upcoming deadlines, overdue checklist items and who is waiting on whom.
argument-hint: "[optional client or deal name]"
---

Show my transaction status with the `transactions` skill, following its playbook and house rules exactly.

Deal, if I named one: $ARGUMENTS

Call `ace_my_transactions`. With a deal named, open it with `ace_transaction_room`. Give me what is due in the next 7 days, what is overdue, and one line per open deal. If the Transaction Manager is locked because the account does not have Ace Trove, say it is locked, tell me the next step, and offer the plain deal list from `fetch_deals`.
