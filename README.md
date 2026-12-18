# WEIR AI for Claude

Plugin that connects Claude to [WEIR AI](https://weir.ai), the identity-rights platform.

## What's inside
- **Connector**: `https://wapi.weir.ai/mcp` (sign in with your WEIR AI account for your own licenses and mentions)
- **Skills**: `check-likeness-rights`, `review-mentions`, `draft-takedown`, `manage-roster`, `weir-account-steps`
- **Commands**: `/weir-check <name>`, `/weir-mentions`, `/weir-roster`

## Install (Claude Code)
```
/plugin marketplace add weirai/claude-plugin
/plugin install weir-ai@weir-ai
```

## Guardrails
- A catalog listing, a missing listing or a missing field is never permission. Users can buy earn licenses on WEIR AI; Claude shares the price and link but never completes a purchase.
- Mentions are detections to review, not confirmed infringement.
- Claude drafts takedowns; people submit them in WEIR AI.
- Identity verification, biometric consent, payouts, payments and consents are person-only; Claude points to the right WEIR AI page.
- Claude never asks for passwords, codes, keys or tokens.

## Example prompts
- "Can I use Percy Carrion's likeness in an AI video ad?"
- "Show my WEIR AI licenses and any new mentions."
- "Search WEIR AI for possible mentions of Charlie Chaplin."
- "Draft a takedown for this fake ad using my face: <link>"

## Support
support@weir.ai · [Privacy](https://weir.ai/privacy) · [Terms](https://weir.ai/terms)
