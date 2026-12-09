---
description: Call prep for one contact - who they are, what they want, what has been said, scores, open deals, remembered facts and the best next step.
argument-hint: "<contact name, email or phone>"
---

Prepare me for a conversation with this contact using the `contact-prep` skill, following its playbook and house rules exactly.

Contact: $ARGUMENTS

If no contact was given, ask me who. Resolve the person with `switchToPersonContext` (ask me to choose if several match), then call `ace_prepare_call_for_fub` and `get_contact_360` (plus `ace_vault_search` in the Living Context Vault when additional documents are on file). Lead with any recorded decline or non-prospect role. Give me a one-screen brief and one opening line tied to a real fact from the record, paired with Follow Up Boss's phone-lookup card when the official Follow Up Boss connector is active, and offer `ace_debrief_call_for_fub` after the call.
