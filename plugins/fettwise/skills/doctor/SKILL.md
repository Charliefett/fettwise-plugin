---
name: doctor
description: Check that a Fettwise setup is working. Use when someone says "doctor", "check my setup", "is Fettwise working", "something's broken", or Fettwise tools aren't showing up. Reports what works, what's missing and the one fix to do first. Free. Read-only: never changes anything without asking.
---

# Fettwise doctor

Find out what works and what doesn't, then give the single most useful fix first. Change nothing yourself; ask before any fix.

## Checks (in order)

1. **Plugin loaded.** You are running this skill, so yes. Note the app they're using (Claude Code, Claude Desktop, claude.ai, other).
2. **Profile.** Is there a `fettwise/profile.md` in their folder (or their profile in the app's instructions/memory)? Missing → suggest running `setup`.
3. **Wins log.** Is there a `fettwise/wins.md`? Missing is fine; note it.
4. **Premium connection.** Are the Fettwise premium tools available (`status`, `catalog`, `search`, `open`)?
   - Available → call `status` and report their access level.
   - Not available → they are not connected. Point them to the `connect` skill.
   - Available but says sign-in expired → they need to reconnect: in Claude Code run `/mcp`, pick fettwise, choose Authenticate.
5. **Instructions size.** If their standing instructions are very long (more than about a page), say that long instructions cost tokens in every chat and offer to help shorten them (only with their OK).

## Report

```
Fettwise doctor
✅ Working: ...
⚠️ Needs a fix: ...
👉 Do this first: one step
```
Keep it under 10 lines. If everything works, say so in one line and suggest one thing to try next.
