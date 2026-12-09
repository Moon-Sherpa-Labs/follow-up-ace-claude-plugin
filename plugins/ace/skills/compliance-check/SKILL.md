---
name: compliance-check
description: Checks a real-estate message, listing description, ad or social post for Fair Housing, licensing and AI-disclosure problems using Follow Up Ace's compliance scan, then rewrites the flagged parts. Use when the user asks "is this okay to send", "check this for Fair Housing", "review this listing description", "compliance check", "can I say this", or pastes client-facing copy before sending or publishing it.
---

# Compliance check

Read `house-rules.md` in this folder first. It is binding. Section 7 is the standard.

The job: a clear verdict, the exact phrases at issue, and a clean version the agent can use.

## Tools

| Tool | Seat | Add-on |
| --- | --- | --- |
| `scan_message_for_compliance` | any | — |

## Playbook

1. **Get the exact text.** Use what the user pasted or the draft from this conversation. Do not paraphrase before scanning.
2. **Scan.** Call `scan_message_for_compliance` with the full text. It returns the number of violations, the top severity, each matched problem with a recommendation, and guidance for a rewrite.
3. **Read it yourself as well.** The scan is the tool of record, but apply section 7 of the house rules too: describing people instead of the property, rating a neighborhood, hinting at who should or should not live somewhere, promising an outcome, or giving legal, tax or lending advice.
4. **Rewrite** only the parts with a problem. Keep the agent's voice and every true property fact.
5. **Scan the rewrite.** Do not call a version clean until its own scan comes back clean.

## Present

- **Verdict**: clean, or the number of issues and the highest severity, in the tool's words.
- **What to change**: the original phrase, why it is a problem in one line, the replacement.
- **Clean version**: the full rewritten text, ready to copy.
- One line on anything outside the scan that the agent should still check with their broker, such as state advertising rules or brokerage disclosure wording.

## Do not

- Do not call a message "compliant" or "legally approved". Say the scan found no issues. The agent and their broker stay responsible.
- Do not soften a high-severity finding because the user is in a hurry.
- Do not send anything from this skill. Sending belongs to the draft-follow-up skill, after approval.
- If the scan itself fails, say it could not run. Do not substitute your own review for a clean result.
