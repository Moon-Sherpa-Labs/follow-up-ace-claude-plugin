---
name: draft-follow-up
description: Drafts a text, email or call script for a real-estate client from their Follow Up Boss record with Follow Up Ace, checks it for Fair Housing and compliance problems, and sends an email only after the user approves the final wording. Use when the user asks to "draft a text to", "write an email to", "follow up with", "reply to", "check in with", "send a note to", "write a call script for", or wants a value touch, anniversary note or re-engagement message for a contact.
---

# Draft a follow-up

Read `house-rules.md` in this folder first. It is binding. Sections 4, 7 and 8 matter most here.

The job: a message the agent would be glad to have written, grounded in the record, safe to send, and sent only on their say-so.

## Tools

| Tool | Seat | Add-on |
| --- | --- | --- |
| `switchToPersonContext` | any | — |
| `get_contact_360` | any | — |
| `ace_prepare_outreach_for_fub` | agent | — |
| `ace_read_contact_gmail_thread` | agent | — |
| `ace_vault_search` | any | — |
| `ace_memory_recall` | agent | — |
| `read_contact_memory` | any | — |
| `fetch_templates` | any | — |
| `merge_email_template` | any | — |
| `fetch_text_message_templates` | any | — |
| `merge_text_message_template` | any | — |
| `scan_message_for_compliance` | any | — |
| `sendEmail` | any | — |
| `ace_draft_value_touch` | agent | — |
| `ace_send_draft` | agent | — |
| `ace_action_draft` | agent | — |
| `ace_action_confirm` | agent | — |
| `ace_action_cancel` | agent | — |
| `create_note` | any | — |

## Playbook

1. **Run one-call Co-Pilot pre-flight when drafting for Follow Up Boss.** Resolve the contact with `switchToPersonContext` if you only have a name, then prefer `ace_prepare_outreach_for_fub` to pull scores, agent voice, contact memory, Living Context Vault [p. N] citations, OAuth-scoped tracked Gmail replies (or call `ace_read_contact_gmail_thread` directly when inspecting an ongoing thread), Collision Firewall checks (Ylopo, Lead Engage, Texting Betty, StreetText, Structurely, DNC, or landline blocks), and server-side compliance screening in a single roundtrip. If you need deeper context, follow with `get_contact_360`, `ace_memory_recall`, `read_contact_memory`, and `ace_vault_search`.
2. **Stop signs first.** If the record shows a standing decline or a non-prospect role, stop and tell the agent before drafting anything. If an external texting responder is active, advise switching from text to a personal call or email to avoid double-texting.
3. **Find the real reason to write.** Something the client said, asked for or did: a showing, a question left open, a listing they viewed, a date they mentioned. When contracts, inspection reports, pre-approvals, or forwarded documents are on file, cite verbatim [p. N] facts from the Living Context Vault. No real reason on record: say so and ask the agent what prompted the message. Do not write a hollow check-in.
4. **Pick the channel.** Use the recommended channel returned by `ace_prepare_outreach_for_fub` (respecting any external texting guardrail). The agent's request wins if they named one and no safety block forbids it.
5. **Draft.**
   - **Text**: one to three sentences, first name, one question or one next step.
   - **Email**: a specific subject, a few short paragraphs, one clear ask, the agent's saved signature.
   - **Call script**: an opening line, two or three questions, and a way to end with a next step.
   - The team has a template for this: `fetch_templates` or `fetch_text_message_templates`, then the matching merge tool to render it for this person. Show the rendered result.
6. **Check it.** Run `ace_prepare_outreach_for_fub` with the candidate draft (or `scan_message_for_compliance`) on the exact text. Fix anything flagged, scan again, and tell the agent what you changed.
7. **Show the final draft and stop.** Ask: send it, change it, or keep it as a draft.

## Sending, only after a clear yes on the final text

- **Email you drafted here**: `sendEmail` with `confirm: true`. It goes out through the agent's connected Gmail. Use the email address on the contact's record as the recipient and show it with the draft. If the server's compliance review changes the wording, it returns the revised draft without sending: show the new version and ask again.
- **A value touch for a past client** (equity check-in, home anniversary, seasonal note): `ace_draft_value_touch` composes and stores the draft and returns its suggestion id. It never sends. After the agent reads it and says yes, `ace_send_draft` with that id sends the stored draft. You cannot change the stored wording through the send tool.
- **Text message**: Ace does not send texts. After `scan_message_for_compliance` passes, if the official Follow Up Boss connector is connected in this chat (Co-Pilot mode), stage the verified text into Follow Up Boss's message-drafting review card so the agent reviews and clicks Send there. Otherwise, hand the final text copy to the agent to send from their phone or Follow Up Boss.
- **When Gmail is not connected in Ace**: if the official Follow Up Boss connector is connected in this chat, stage the compliance-checked email into Follow Up Boss's message-drafting review card for the agent to review and click Send there. Otherwise, tell the agent to connect Gmail in the Ace workspace under Settings → Integrations.
- Report "sent" only when the tool result says it sent. Otherwise say exactly what it returned.

## After

- Offer to log what happened: draft the note, then `create_note` once approved.
- A follow-up task or a stage change: queue it with `ace_action_draft`, show it, then `ace_action_confirm` on a yes, or `ace_action_cancel`.

## Do not

- Do not send on an approval given for an earlier version of the text.
- Do not route an email or a text through `ace_action_draft`. It refuses both by design.
- Do not include private notes, scores, tiers or anything the client has not told the agent directly.
- Do not quote a home value or equity figure to a client without "(est.)" and without the agent asking for it.
