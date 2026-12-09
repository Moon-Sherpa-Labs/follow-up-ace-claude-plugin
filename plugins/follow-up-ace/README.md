# Follow Up Ace for Claude

Work your Follow Up Boss book from Claude the way a top agent works it. This plugin connects Claude to the Follow Up Ace connector and adds the playbooks for the jobs agents and team leads do every day.

## What you need

- **An Ace Pro seat.** The Claude / ChatGPT connector needs an Ace Pro seat. If your team pays for your seat, ask your Ace account admin to move you to Ace Pro. If you pay for your own seat, upgrade in the Ace workspace under Settings → Subscription.
- **Your own Follow Up Boss login connected to Ace.** Open Ace inside Follow Up Boss, or the Ace workspace under Settings → Integrations, and choose Connect as yourself. Ace then sees only what Follow Up Boss lets you see.
- Some reports are part of the **Ace Trove** add-on (Team Cockpit, the Transaction Manager, seller intent and others). Without it those reports say they are locked and the rest keeps working.

## Install

Guide with every option: https://followupace.com/install/claude-plugin/

**Claude Code**

```
/plugin marketplace add Moon-Sherpa-Labs/follow-up-ace-claude-plugin
/plugin install follow-up-ace@follow-up-ace
```

**Claude desktop app or claude.ai (Cowork and chat)**

Download https://followupace.com/downloads/follow-up-ace-claude-plugin.zip, then open Customize → Plugins → Add → Upload plugin and choose the file.

**After installing**, connect the Follow Up Ace connector the plugin adds (in Claude Code run `/mcp`; in the desktop app and claude.ai use the plugin's Connectors tab). Sign in with the email on your Ace Pro seat and the 6-digit code sent to that inbox. Then run `/follow-up-ace:setup`.

If you already added Follow Up Ace as a custom connector, you can keep it or remove it. You only need one.

## Commands

| Command | What it does |
| --- | --- |
| `/follow-up-ace:today` | Your start-of-day plan: who to call first and why, alerts, calendar, deals to watch |
| `/follow-up-ace:prep <contact>` | A one-screen brief before a call or meeting |
| `/follow-up-ace:pipeline` | Every active deal graded, with the move for the ones that need it |
| `/follow-up-ace:new-leads` | New leads ranked by how long they have waited, with a ready first message |
| `/follow-up-ace:draft <contact> <purpose>` | A text, email or call script from the record, checked, and sent only on your yes |
| `/follow-up-ace:check <text>` | Fair Housing and compliance check with a clean rewrite |
| `/follow-up-ace:closings` | Contract-to-close: deadlines, overdue items, who is waiting on whom |
| `/follow-up-ace:sellers` | Likely sellers in your sphere, or one contact or address |
| `/follow-up-ace:team` | Team-lead review: production, response time, risk, lead sources |
| `/follow-up-ace:setup` | Check the connection and get the exact next step if something is missing |

## Skills

Claude picks these up on its own when your request fits.

| Skill | Use it for |
| --- | --- |
| `daily-briefing` | "What should I do today?" |
| `contact-prep` | "Prep me for my call with …" |
| `pipeline-review` | "Which deals are slipping?" |
| `new-lead-response` | "Any new leads?" |
| `draft-follow-up` | "Write a follow-up to …" |
| `compliance-check` | "Is this okay to send?" |
| `seller-opportunities` | "Who in my database might sell?" |
| `transactions` | "What's due on my closings?" |
| `team-lead-review` | "How is my team doing?" |
| `capture-and-sphere` | "Who signed in at my open house?" |

## How it behaves

- **Your book only.** An agent seat sees its own contacts and deals. Team-wide reports are for account admins.
- **Nothing sends without you.** Claude shows the exact draft and waits for your yes. Emails go out through your connected Gmail or as a stored Ace draft. Ace never sends text messages: you get the text to send yourself, or in Co-Pilot mode (when paired with the official Follow Up Boss connector in Claude), Claude runs Ace intelligence and `scan_message_for_compliance` first and then stages the verified text or email into Follow Up Boss's message-drafting review card so you review and click Send there.
- **Co-Pilot with Follow Up Boss.** Pairing this plugin with the official Follow Up Boss connector in Claude gives you Ace's scores, Living Context Vault recall, and Fair Housing compliance checks alongside Follow Up Boss's native message, phone-lookup, and call-logging review cards. Single-call Co-Pilot workflows (`ace_morning_blitz_for_fub`, `ace_prepare_outreach_for_fub`, `ace_prepare_call_for_fub`, `ace_debrief_call_for_fub`, and `ace_read_contact_gmail_thread`) bundle Vault context, Collision Firewall checks, live mortgage math, and structured handoff arguments in one roundtrip.
- **No made-up data.** If a read fails or a report is locked, Claude says so. Home value, home equity and GCI at risk are estimates and are labelled "(est.)".
- **Fair Housing first.** Client-facing drafts are scanned before Claude recommends sending them.

The rules every skill follows are in `shared/house-rules.md`.

## Support

https://followupace.com/support/
