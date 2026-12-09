---
description: Find likely sellers in your sphere, or look up one contact or address - seller tier, estimated equity and years owned, with a respectful reason to reach out.
argument-hint: "[optional contact name or full property address]"
---

Work my seller opportunities with the `seller-opportunities` skill, following its playbook and house rules exactly.

Contact or address, if I gave one: $ARGUMENTS

With a contact, call `ace_contact_seller_intent`. With an address, call `ace_lookup_property`. With neither, build a shortlist from `ace_almanac_homes` and `ace_my_ambassadors`. Every value and equity figure is written "(est.)". If the seller read is locked because the account does not have Ace Trove, say so and continue with what is available.
