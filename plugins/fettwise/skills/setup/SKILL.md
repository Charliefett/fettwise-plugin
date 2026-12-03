---
name: setup
description: Fettwise Day 0 setup. Use when someone has just installed Fettwise, says "set me up", "get started", "start Fettwise" or "Day 0", or asks how to set up their AI. Builds a small personal profile and folder in about 10 minutes and ends with a first real win. Free; no membership needed.
---

# Fettwise setup (Day 0)

Get a new member from nothing to a first real result in about 10 minutes. Setup is only worth it if they leave with something useful today, so keep it short and finish with a win.

## Rules that always apply

- **Never remove or overwrite anything they already have.** If a file, folder, rule or instruction already exists, add to it or leave it alone. Ask before changing anything that is theirs.
- Ask one short question at a time. Accept "skip" for any question.
- Never ask for or store passwords, card numbers, government IDs, or health details.
- Keep their setup thin. Fewer files that get used beat many files that don't.
- Say plainly what you are about to create before you create it.

## Steps

1. **Welcome (one message).** Say what's about to happen: a few quick questions, a small folder for their AI, then one useful thing built for them. About 10 minutes.

2. **Quick questions (ask one at a time, up to 7):**
   1. What should I call you?
   2. What are you mainly using AI for right now? (school, work, a business, personal projects)
   3. If school: what are you studying, and which classes this term? If work: what's your role?
   4. What's one thing that eats your time every week?
   5. How do you like answers: short and direct, or detailed?
   6. Anything you never want me to do? (for example, never send messages for you)
   7. What would make this worth it by the end of today?

3. **Create the folder.** If they are in a folder-based app (Claude Code, Claude Desktop with a folder), create this only where nothing with the same name exists:
   ```
   fettwise/
     profile.md      who they are and how they like to work (from the answers)
     wins.md         things that worked, newest first
   ```
   If they are in a chat-only app, show the profile text and tell them where to paste it (their app's personal instructions or memory), and skip the files.

4. **Write the profile.** Use their own words. Short sections: Name · Using AI for · Classes or role · Biggest time-sink · Answer style · Never do. Show it and ask "Anything to change?" before saving.

5. **First win (the point of Day 0).** Pick from what they said:
   - A syllabus or class list → run the `syllabus-planner` skill on one syllabus.
   - An exam coming up → run the `exam-plan` skill.
   - A time-sink → do one real round of that task with them now.
   - None of these → ask for one small real task and do it.
   Log it at the top of `wins.md` with today's date.

6. **Close (one message).** Tell them:
   - What was set up and where.
   - Three things to try this week, picked from their answers.
   - Free tools they have: `syllabus-planner`, `exam-plan`, `dictionary`, `doctor`.
   - If they are a Fettwise member: run `connect` to unlock premium lessons, updates and tools. If not: Fettwise membership unlocks those at https://library.fettventures.com/.
