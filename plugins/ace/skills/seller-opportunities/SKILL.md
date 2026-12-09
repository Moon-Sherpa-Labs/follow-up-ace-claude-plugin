---
name: seller-opportunities
description: Finds and works likely home sellers in a real-estate agent's Follow Up Boss database with Follow Up Ace - reads a contact's seller-intent tier and the evidence behind it, looks up a property's estimated value, estimated equity and years owned, reviews the agent's Home Almanac homes and past-client ambassadors, and drafts a value touch. Use when the user asks "who in my database might sell", "is this person a likely seller", "look up this address", "what's their equity", "past client check-in", "seller leads", or wants listing opportunities from their sphere.
---

# Seller opportunities

Read `house-rules.md` in this folder first. It is binding. Section 3 on estimates applies to every number here.

The job: a short, evidence-backed list of homeowners worth a conversation, and a respectful reason to start it.

## Tools

| Tool | Seat | Add-on |
| --- | --- | --- |
| `ace_contact_seller_intent` | any | Ace Trove |
| `ace_lookup_property` | any | Ace Trove |
| `switchToPersonContext` | any | — |
| `fetch_people` | any | — |
| `get_contact_360` | any | — |
| `ace_almanac_homes` | agent | — |
| `ace_my_ambassadors` | agent | — |
| `get_market_pulse` | any | — |
| `ace_draft_value_touch` | agent | — |
| `ace_send_draft` | agent | — |

## What this is and is not

- There is no single "list every likely seller" tool on this connection. You build the list from the agent's own book, one contact or address at a time. Say so if the user expects a full-database scan, and point them to Seller Radar in the Ace workspace, which is part of Ace Trove, for the ranked view of their book.
- The two property tools need **Ace Trove**. If they answer "ACE_TROVE_REQUIRED", say the seller read is locked on this account, name the next step from the house rules, and continue with the parts below that do not need it.

## Playbook: one person or one address

1. A named contact: resolve with `switchToPersonContext`, then call `ace_contact_seller_intent`. It returns the cached tier and the signals behind it: years owned, estimated equity, appreciation.
2. Nothing cached, or the user gave an address: call `ace_lookup_property` with the full address. It returns estimated value, estimated equity, years owned, appreciation since purchase, area risk flags and the seller-intent evidence.
3. Call `get_contact_360` for the relationship side: last contact, recorded facts, any standing decline.

## Playbook: build a shortlist

1. Start from people who already own and already know the agent:
   - `ace_almanac_homes` — past clients enrolled in the Home Almanac, with engagement counts. Homeowners who keep opening their report are the warmest.
   - `ace_my_ambassadors` — past clients and sphere contacts who have referred business, with how long since the agent last touched them.
   - `fetch_people` filtered to the agent's past-client or sphere stage or tag. Ask which stage or tag they use if it is not obvious.
2. For the top handful (five to ten, not the whole list), call `ace_contact_seller_intent`.
3. Rank by tier, then by evidence strength, then by how long since the last real conversation.
4. `get_market_pulse` gives current rate and affordability talking points when the agent wants a market angle.

## Present

For each homeowner: name, the tier, the evidence in plain words (years owned, estimated equity as returned, and whether area prices are up since purchase), last real contact, and a suggested reason to reach out. Every value and equity figure carries "(est.)". If the read was tenure-only, say the estimate is limited.

## Starting the conversation

- For a past client, `ace_draft_value_touch` composes an equity check-in, anniversary or seasonal note and stores it as a draft. Show it. After the agent says yes, `ace_send_draft` sends it. Nothing goes out before that.
- For anyone else, use the draft-follow-up skill.
- The message is an offer of something useful, such as an updated estimate or a market note. It never says "our data shows you are likely to sell".

## Do not

- Do not present estimated equity or value as an appraisal, a lender figure or a guaranteed price.
- Do not mention a life event unless the agent recorded it in their own notes, and never to the client unless the client told the agent directly.
- Do not show the 0–100 seller score as a probability of selling. Lead with the tier and the evidence.
