---
name: check-likeness-rights
description: Check whether a real person's name, image or likeness may be used before generating, publishing or commercially using it, or browse who is publicly licensable on WEIR AI. Use when the user asks "can I use [person]", "is [name] licensable", "do I need permission to use [person]'s face, voice or name", wants to read a WEIR license's terms, or is about to create content featuring a real person.
---

# Check likeness rights

## One named person
1. Call `check_identity` with the person's full name.
2. Read the returned status and give a plain verdict (call `license_types` if you need the definitions):
   - **open**: generally free to use under the published terms; point to `terms_url` and any attribution requirement.
   - **earn**: the rights holder offers a paid commercial license. Show the price, currency and billing period when present, and share `purchase_url` if `purchase_available` is true (otherwise give `purchase_unavailable_reason`). The user reviews the terms and buys the license themselves on WEIR AI.
   - **protect**: actively monitored; commercial use is discouraged and may lead to takedowns.
   - **blocked**: no use permitted.
   - **no_public_declaration**: nothing public on WEIR AI. Say plainly that this is **not permission**; suggest getting consent directly.
3. If a `terms_url` or license ID is returned, call `get_public_license` for detail and lead with `terms_url` and `verification_status`.

## Browsing or a specific license ID
- To browse who is licensable, call `search_catalog` (optionally filter by `license_type`), then `get_public_license` for one entry.
- If the user gives a license ID (e.g. WRT2TVR2A), call `get_public_license` directly. `NOT_FOUND_OR_NOT_PUBLIC` means private or nonexistent; it reveals nothing and is never permission.

## Rules
- A listing, a missing listing or a missing field is never permission. Only the license terms plus a completed licensing step on WEIR AI grant rights.
- `self_declared` entries are claims, not verified grants. `is_verified` refers to the rights holder's identity, not whether the listing is real.
- "Anonymous" as a display name is the rights holder's privacy choice, not missing data.
- Claude never completes a purchase or payment. It shares the price and the WEIR AI link; the user buys the license themselves on WEIR AI.
- Reuse license IDs already in the conversation instead of asking again.
