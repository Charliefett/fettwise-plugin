# Fettwise

Set up your AI in 10 minutes and get more out of it every week. Free to install. Connect a Fettwise membership to unlock premium lessons, updates, builds and tools.

## Install (Claude desktop app or claude.ai)

1. Open **Plugins** in the sidebar (called **Customize** in older versions).
2. Choose **Add**, then **Add marketplace**, and enter `Charliefett/fettwise-plugin`.
3. Add **Fettwise** from the list.

Then say **"set me up"** to run the free Day 0 setup.

## Install (Claude Code)

```
claude plugin marketplace add Charliefett/fettwise-plugin
claude plugin install fettwise@fettwise
```

## Free, no account needed

| Skill | What it does |
|---|---|
| `setup` | A few quick questions, a small profile for your AI, and a first real win |
| `syllabus-planner` | One syllabus → every graded item and due date, each with the line it came from |
| `exam-plan` | A dated 7-day study plan for one exam, built from your own material |
| `dictionary` | Plain-English meanings of AI words |
| `doctor` | Checks your setup and tells you the one fix to do first |
| `whats-new` | What's new in Fettwise this week |

## Premium, with a Fettwise membership

| Skill | What it does |
|---|---|
| `connect` | Signs you in once. No keys to copy |
| `learn` | Fettwise lessons and builds, applied to your own classes and projects |
| `get-updates` | New tips, updates and packs: previewed first, applied only when you say yes |
| `ask-fettwise` | Answers using Fettwise's methods |
| `project` | Group projects with Groundwork: shared ideas, a deliverable built by your AI, practice, a final piece and a summary |

Premium content is not in this plugin. It is delivered from the Fettwise server, one item at a time, to a signed-in member. Become a member at https://library.fettventures.com/.

### Connect

**Claude desktop app or claude.ai:** open **Fettwise** under Plugins → **Connectors** tab → **Connect** → sign in → **Allow**.

**Claude Code:** type `/mcp` → **fettwise** → **Authenticate** → sign in → **Allow**.

**ChatGPT, or Claude without the plugin:** add a custom connector with this URL, then sign in and press **Allow**:

```
https://zrvwiqraqgrifgouzqrn.supabase.co/functions/v1/fettwise-mcp
```

Disconnect any time at https://library.fettventures.com/oauth/apps/.

## What Fettwise can and can't see

- The Fettwise server sees who you are (your Fettwise sign-in) and which item you opened. That's all.
- It never sees your files, chats or projects. The plugin has no hooks and runs no background code.
- Nothing is changed in your setup without your yes, and nothing you already had is removed.

## Updating

```
claude plugin marketplace update fettwise
claude plugin update fettwise@fettwise
```

Premium items update on the server, so you always get the current version without reinstalling.

## Legal

The plugin code and the free skills are MIT licensed (see LICENSE). Premium Fettwise content is licensed to each member for personal use under the [Fettwise Terms](https://library.fettventures.com/terms/v2.0.html); sharing or reselling it is not allowed. [Privacy](https://library.fettventures.com/privacy/v2.0.html) · Fett Ventures LLC · hello@fettventures.com
