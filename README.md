# Follow Up Ace plugin for Claude

A Claude plugin marketplace with one plugin, **`ace`**: work your Follow Up Boss book from Claude, with a morning briefing, call prep, pipeline and transaction reviews, new-lead response, compliant drafts you approve before anything sends, and team-lead reviews.

- Plugin and what it does: [`plugins/follow-up-ace/README.md`](plugins/follow-up-ace/README.md)
- Install guide: https://followupace.com/install/claude-plugin/
- Support: https://followupace.com/support/

```
/plugin marketplace add Moon-Sherpa-Labs/follow-up-ace-claude-plugin
/plugin install follow-up-ace@follow-up-ace
```

## Data it sends

The plugin adds one remote connector, `https://followupace.com/mcp`. Everything else is Markdown instructions for Claude. When you use it, Claude sends your requests to that connector, which reads and writes your own Follow Up Boss CRM and your Follow Up Ace data, under your own Follow Up Boss login. Nothing runs on your machine. Privacy policy: https://followupace.com/privacy

Needs an Ace Pro seat.

## License

Proprietary. All rights reserved. See [LICENSE](LICENSE).
