---
name: transactions
description: Tracks real-estate deals from contract to close with Follow Up Ace's Transaction Manager - open transactions, key dates and countdowns, checklist progress, overdue and missing items, parties, documents, and grounded answers about one deal. Use when the user asks "what's happening with my closings", "what's due on this deal", "when is the inspection deadline", "what's overdue", "transaction status", "who is the lender on", or "am I capped" and commission progress.
---

# Transactions

Read `house-rules.md` in this folder first. It is binding.

The job: no deadline is missed. The agent sees what is due, what is late and who is waiting on whom.

## Tools

| Tool | Seat | Add-on |
| --- | --- | --- |
| `ace_my_transactions` | agent | Ace Trove |
| `ace_transaction_room` | agent | Ace Trove |
| `ace_transaction_ask` | agent | Ace Trove |
| `ace_my_commissions` | any | Ace Trove |
| `ace_transactions_board` | team lead | Ace Trove |
| `get_milestones_this_week` | team lead | — |
| `fetch_deals` | any | — |
| `fetch_deal_by_id` | any | — |

## Ace Trove

The Transaction Manager is part of the Ace Trove add-on and the team must have Transactions switched on. If a tool answers "ACE_TROVE_REQUIRED", say the Transaction Manager is **locked** on this account and give the next step from the house rules. Then offer the plain Follow Up Boss view: `fetch_deals` for the agent's active deals with stage, price and projected close date. Be clear that this view has no checklist, no deadlines and no parties.

## Playbook

1. **The book.** Call `ace_my_transactions`. Each open transaction comes with side, price, acceptance date and where that date came from, projected close, days to close, current phase and checklist progress, including how many items are awaiting review and how many are overdue.
   - A file flagged historical is an old one nobody is running. Its stale items are counted separately. Do not add them to the overdue headline.
   - A divergence flag means Follow Up Boss's stage has moved ahead of the file. Point it out.
   - If the response says it hit its read cap, the totals understate the book. Say so.
2. **One deal.** Call `ace_transaction_room` with the deal id from step 1. It returns key dates with countdowns, the current phase and its gate, every checklist item with its state and due date, the parties with contact details, documents and their approval state, links and notes. A deal the agent is not on answers not found, the same as a deal that does not exist.
3. **A specific question** ("has the appraisal been ordered?", "what did the lender last send?"): call `ace_transaction_ask` with the deal id and the question. The answer is built only from Ace's record of that deal, each claim has a citation, and it always lists what Ace cannot see. Pass those gaps on. This tool is metered per account per month, so use it for real questions and not for browsing.
4. **Commission progress** ("am I capped?", "what's my split?"): `ace_my_commissions`. It needs a commission plan set up by a team lead. Deals with no recorded commission are marked estimated: keep the "(est.)".

## Team leads and transaction coordinators

`ace_transactions_board` shows every active deal across agents with gate states, and `get_milestones_this_week` lists the deal milestones in the next seven days. An agent seat gets "scope_denied" on both: use the agent playbook.

## Present

- **Due in the next 7 days**: deal, item, date, days left, who owns it.
- **Overdue**: deal, item, days late, and what the gate is protecting.
- **Waiting on review**: items submitted and not yet accepted.
- **Each open deal in one line**: client, side, phase, days to close, checklist progress.
- A manually entered acceptance date is the agent's own entry. Label it that way, not as something Follow Up Boss holds.

## Do not

- Do not state a contract deadline that the tool did not return. Deadlines come from the file, never from a typical-timeline guess.
- Do not give legal advice about contingencies or what happens if a deadline is missed. Name the item and tell the agent to confirm with their broker, transaction coordinator or attorney.
- These tools are read-only. Do not say a checklist item was completed or a date was changed from here.
