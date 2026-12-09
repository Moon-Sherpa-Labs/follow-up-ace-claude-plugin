---
description: Check that Follow Up Ace is connected and working in Claude, and get the exact next step if it is not - Ace Pro seat, your own Follow Up Boss login, or read and write access.
---

Check my Follow Up Ace connection.

1. Call `fetch_me`. If it returns my profile, tell me who I am signed in as and that the connection works.
2. If it fails, read the error and give me the one matching next step from the table below. Do not guess and do not retry in a loop.

| Error | Next step |
| --- | --- |
| Not connected, or asks me to sign in | In Claude, open the Follow Up Ace connector and connect it. Sign in with the email on my Ace Pro seat and the 6-digit code sent to that inbox. |
| "Pro license required or expired" | The connector needs an Ace Pro seat. Relay the message in the error: if my team pays for my seat, I ask my Ace account admin to move me to Ace Pro; if I pay for my own seat, I upgrade in the Ace workspace under Settings → Subscription. |
| Code "PRO_CHECK_UNAVAILABLE" | The plan check failed. Try again in a minute. |
| Code "NEEDS_FUB_USER_OAUTH" | Connect my own Follow Up Boss login: open Ace inside Follow Up Boss, or the Ace workspace under Settings → Integrations, and choose Connect as yourself. Show me the link from the error. |
| Code "NEEDS_FUB_REAUTH" | My Follow Up Boss connection expired. Reconnect as above, or ask an account admin if the error says the account connection expired. |
| Code "ACCOUNT_FUB_NOT_CONNECTED" | An account admin has to finish connecting Follow Up Boss, using the link in the error. |

3. If step 1 worked:
   - Check whether the official Follow Up Boss connector is also active alongside Ace in this Claude session (Co-Pilot setup). If it is, confirm that both connectors are ready: Ace provides intelligence, Living Context Vault recall, Fair Housing compliance checks (`scan_message_for_compliance`), and single-call Co-Pilot workflows (`ace_morning_blitz_for_fub`, `ace_prepare_outreach_for_fub`, `ace_prepare_call_for_fub`, `ace_debrief_call_for_fub`, `ace_read_contact_gmail_thread`), while Follow Up Boss's connector provides native message and call-logging review cards so the agent always reviews and clicks Send there. If only Ace is connected, note that everything in Ace works on its own and pairing the official Follow Up Boss connector adds native text and call review cards.
   - Tell me what I can ask for next: /follow-up-ace:today, /follow-up-ace:prep, /follow-up-ace:pipeline, /follow-up-ace:new-leads, /follow-up-ace:draft, /follow-up-ace:check, /follow-up-ace:closings, /follow-up-ace:sellers and /follow-up-ace:team.

Setup guide: https://followupace.com/install/claude-plugin/
