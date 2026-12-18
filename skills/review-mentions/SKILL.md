---
name: review-mentions
description: Review detected mentions of the user's (or a roster client's) name or likeness on WEIR AI, or search for possible mentions of any person's name. Use when the user asks "what new mentions do I have", "review my mentions", "who is using my likeness", or "search for mentions of [name]".
---

# Review mentions

## The user's own licenses (needs a connected WEIR AI account)
1. Call `list_licenses` to find the licenses the account owns or manages (roster clients appear here if the account may see them).
2. Call `list_license_mentions` with the license's `external_id`. Reuse IDs already in the conversation.
3. Present a short table: date, source link (when provided), match type, confidence, status.
4. Group them as: likely licensed use, needs review, possibly unauthorized.

## Any person's name (public)
- Call `search_mentions` with the full name. Results are candidate matches only.
- Some rows may be hidden: `redacted` (not connected) or `hidden_low_confidence`. Report the counts and give `results_url` so the user can see everything on WEIR AI.

## Rules
- **Mentions are detections to review, not confirmed infringement.** Never call one infringement, and never claim a match is the person.
- Deep mentions (face and likeness matching) can only be turned on by the person after verifying their identity at https://weir.ai/ida/activate-protection. Say so if that is what's missing.
- If a tool returns `AUTHENTICATION_REQUIRED`, explain that WEIR AI needs the user's account to be connected in this assistant's connection settings, then retry once connected. Never ask for passwords, codes, keys or tokens in chat.
- For anything that looks unauthorized, offer the `draft-takedown` skill.
