---
description: Check a message, listing description, ad or post for Fair Housing and compliance issues and get a clean rewrite.
argument-hint: "<paste the text to check>"
---

Check this text with the `compliance-check` skill, following its playbook and house rules exactly.

Text: $ARGUMENTS

If no text was given, use the most recent draft in this conversation, or ask me to paste it. Run `scan_message_for_compliance` on the exact text, tell me the verdict and each phrase to change with the reason, give me a clean version, and scan the clean version before calling it clean.
