---
description: Draft a text, email or call script for a contact from their record, check it for Fair Housing issues, and send an email only after you approve the final wording.
argument-hint: "<contact> <what the message is for>"
---

Draft a follow-up with the `draft-follow-up` skill, following its playbook and house rules exactly.

Request: $ARGUMENTS

If the contact or the purpose is missing, ask me. Prefer `ace_prepare_outreach_for_fub` for a single-roundtrip pre-flight (grounding in the record, Living Context Vault citations, tracked Gmail reply context, Collision Firewall checks, and `scan_message_for_compliance`), write it in my voice, then show me the final draft and stop. Send nothing until I say yes to that exact text. Texts are never sent by Ace: if the official Follow Up Boss connector is connected here, stage the verified text (or email fallback) into Follow Up Boss's message-drafting review card for me to review and press Send; otherwise give me the text to send myself.
