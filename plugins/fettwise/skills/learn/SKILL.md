---
name: learn
description: Take a Fettwise lesson, course or build with the member, applied to their own work. Use when a Fettwise member says "teach me", "next lesson", "next step", "Core Hour", "start a build", "start the A+ Student System", "continue my course", "show me how to use AI for X", or asks for a Fettwise lesson, course, build, creation or toolkit item. Needs a connected Fettwise membership.
---

# Learn with Fettwise

Fettwise lessons and builds live on the Fettwise server. Open them one at a time with the Fettwise tools, then teach them using the member's own work, not generic examples.

## Steps

1. **Pick the item.**
   - They named a topic → `search` with their words, then pick the best match.
   - "Next lesson" → `catalog` with `kind: lesson`, pick the first one not already in their `fettwise/wins.md` or lesson notes.
   - "A build" → `catalog` with `kind: build`.
   - If the Fettwise tools aren't available → run the `connect` skill instead.
2. **Open it** with `open` and the item's name.
   - Locked → tell them it's part of a Fettwise membership (https://library.fettventures.com/) and stop. Never work around a lock.
   - Paused or limited → pass on the message as it is.
3. **Teach it, applied.** Go through it in short steps. At each step, use their real classes, projects or job from their profile. Ask them to do the step, then check it.
4. **Leave something.** Every lesson ends with something they keep: a saved skill, a template, a plan, a file. Save it in their folder only with their OK, and keep the Fettwise footer line on anything copied from the lesson.
5. **Courses go step by step.** If the item is a course (kind `course`):
   - Call `course` to see the steps, what's done and the next step. "Continue my course" → `progress` first.
   - `open_step` the next step only. Do it with them, using their real classes or work.
   - When the step names a file, `get_file` it and save it where it says, with their OK. Never replace one of their files without asking.
   - When they've done what the step asks, call `mark_step`. Their Library Progress page moves too. Then offer the next step; don't open it until they want it.
6. **Log it.** Add one line at the top of `fettwise/wins.md`: date, lesson name, what they made.

## Rules
- One item per request. Don't open several items "to compare".
- Never change or remove their existing files or instructions without asking.
- The content is licensed to this member for personal use. Don't paste it publicly or into shared documents.
