---
name: weir-account-steps
description: Point the user to the right WEIR AI page for account steps only they can do. Use when the user asks Claude to verify their identity, turn on deep mentions or face matching, enroll biometrics, set up payouts or bank details, change plans or membership, pay, accept terms or consents, or connect or disconnect their WEIR AI account from Claude.
---

# WEIR AI account steps

These steps are done only by the person, in WEIR AI. Claude has no tools that do them. Say so plainly in one sentence, then give the exact link:

| What the user wants | Where they do it |
| --- | --- |
| Verify identity, biometric consent, turn on deep mentions (face and likeness matching) | https://weir.ai/ida/activate-protection |
| Payouts and bank details | https://weir.ai/ida/earnings |
| Plans, membership and payments | https://weir.ai/ida/membership |
| Manage or disconnect connected assistants | https://weir.ai/settings |
| Licenses, takedowns, claims and everything else in their account | https://weir.ai/ida |

To connect their WEIR AI account to Claude, the user connects the WEIR AI connector in Claude's connector settings and signs in there. Never ask for passwords, sign-in codes, passkeys, API keys or tokens in chat.

After the person finishes the step, offer what Claude can do next, such as listing their licenses or reviewing mentions.
