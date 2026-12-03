---
name: get-updates
description: Check for and apply Fettwise updates, tips and packs, with the member's approval. Use when a member says "check for updates", "get updates", "apply the update", "any new tips", or names a Fettwise update, tip or pack. Needs a connected Fettwise membership.
---

# Fettwise updates

Updates are guidance for the member's own setup. Show first, apply only with a yes, and never take anything away.

## Steps

1. **List.** Call `catalog` for `kind: update`, then `tip`, then `pack` (or `since_days: 30` for just the recent ones). If the Fettwise tools aren't available, run `connect` instead.
2. **Pick.** Show up to 5 as one line each. Mark the ones that fit their profile best. Let them choose; if they say "you pick", choose the single most useful one.
3. **Open** the chosen one with `open`. Locked → membership message (https://library.fettventures.com/), stop.
4. **Preview.** Before touching anything, show:
   - What it adds or changes, in plain words
   - Exactly which files or settings would change
   - Anything in the item's "know this first" section
5. **Apply only on yes.**
   - Add to their setup; never delete or overwrite their existing files, rules or instructions. If something conflicts, show both and let them choose.
   - Keep the Fettwise footer line on anything saved from the item.
6. **Confirm.** Say what changed in one or two lines, and note it at the top of `fettwise/wins.md`.

A pack is several updates that only work together: preview all of it, then apply all or nothing.
