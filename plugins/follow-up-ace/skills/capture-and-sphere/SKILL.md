---
name: capture-and-sphere
description: Works a real-estate agent's lead-capture pages and sphere in Follow Up Ace - open-house sign-in forms, lead magnets, the agent's public Ace Page, client packets, referrals from past clients, and Home Almanac homes - showing who signed in or asked to be contacted, which links to share, and who to thank or follow up with. Use when the user asks "who signed in at my open house", "any new leads from my page", "send me my lead magnet link", "who opened the packet", "who has referred me", "my referrals", "home almanac", or "what should I share to get leads".
---

# Capture and sphere

Read `house-rules.md` in this folder first. It is binding.

The job: every person who raised a hand gets a follow-up, and the agent always has the right link to share.

## Tools

| Tool | Seat | Add-on |
| --- | --- | --- |
| `ace_forms_list` | any | — |
| `ace_form_leads` | any | — |
| `ace_lead_magnets` | any | — |
| `ace_lead_magnet_leads` | any | — |
| `ace_pages_status` | any | — |
| `ace_page_leads` | any | — |
| `ace_client_packets` | any | — |
| `ace_packet_leads` | any | — |
| `ace_my_ambassadors` | agent | — |
| `ace_almanac_homes` | agent | — |
| `ace_draft_value_touch` | agent | — |
| `ace_captures_inbox` | team lead | — |
| `ace_referral_pipeline` | team lead | — |

## Playbook: "who came in?"

1. **Open house or form sign-ins.** `ace_forms_list` to find the form, then `ace_form_leads` for that form. Each submission has the name, contact details, their answers and whether it reached Follow Up Boss.
2. **Lead magnet leads.** `ace_lead_magnets`, then `ace_lead_magnet_leads` for one magnet.
3. **Ace Page inquiries.** `ace_pages_status` for the agent's page, then `ace_page_leads`.
4. **Packet activity and referrals.** `ace_client_packets`, then `ace_packet_leads` for one packet: who opened what, and the people the client referred through it.
5. A team lead who wants everything at once: `ace_captures_inbox`. It merges all five capture tools, newest first, and can show only the leads held as likely junk so real ones can be rescued. If it names a source as degraded, say that source could not be read.

For each new person, note whether they reached Follow Up Boss. If delivery failed or is pending, tell the agent so the lead is not lost. Then offer the new-lead-response skill for the freshest ones.

## Playbook: "what do I share?"

- `ace_forms_list`, `ace_lead_magnets`, `ace_pages_status` and `ace_client_packets` each return the public share link. Give the link exactly as returned. If a per-agent attributed link is returned, prefer it so the lead is credited to the agent.
- Suggest one fitting use per link (an open house this weekend, a seller-equity magnet for the sphere, the Ace Page in an email signature). Do not write claims about results.

## Playbook: the sphere

- `ace_my_ambassadors` — the past clients and sphere contacts who have actually sent business, ranked by referral GCI (est.), with how long since the agent last touched them. The ones not touched in a long time come first.
- `ace_almanac_homes` — the homes enrolled in the monthly homeowner report, when each last went out, and what is stopping the ones that will not send (for example the homeowner has not opted in).
- A thank-you or check-in for a past client: `ace_draft_value_touch` composes it as a stored draft. Follow the draft-follow-up skill to show it and send it after approval.
- A team lead tracking referrals across the account: `ace_referral_pipeline`.

## Present

- **New people to follow up**: name, where they came from, when, what they asked, whether they are in Follow Up Boss.
- **Links to share**: the tool, the link, one suggested use.
- **Sphere**: ambassadors to thank, almanac homes that need attention.
- Stats are quoted as returned. A stat the tool omits is not zero: leave it out. A conversion rate with no views is not 0%.

## Referral rules

- Thanking someone for a referral is good practice. Offering money, gifts or anything of value **for** a referral can violate RESPA. Do not draft an incentive, a reward or a "refer and get" offer. If the agent asks for one, say why and offer a plain thank-you.
- Ace has no ratings or reviews data. Do not write or imply a star rating or a review count for the agent.

## Do not

- Do not read out a visitor's details to anyone except the agent whose page or form they used. The tools already scope this: do not try to get around a refusal.
- Do not mark a lead as contacted or delivered unless the result says so.
- Do not create, edit or publish a page, form, magnet or packet from here. These tools are read-only: pages, forms, magnets and packets are built in Ace itself.
