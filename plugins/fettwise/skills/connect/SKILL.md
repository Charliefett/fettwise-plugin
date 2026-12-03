---
name: connect
description: Connect a Fettwise membership to unlock premium lessons, updates, builds and tools. Use when someone says "connect Fettwise", "unlock premium", "sign in to Fettwise", "I'm a member, how do I get the content", or a premium tool says they aren't signed in.
---

# Connect Fettwise

Premium Fettwise content lives on the Fettwise server, not in this plugin. Connecting signs the member in once; after that their AI opens premium items for them when needed. There is no key to copy.

## Check first

If the Fettwise tools (`status`, `catalog`, `search`, `open`) are available, call `status`:
- Member, tester or staff → they're already connected. Say so and suggest `learn` or `get-updates`.
- Free → connected, but premium needs a membership: https://library.fettventures.com/
- Error about signing in → walk them through the steps below.

## Steps by app

**Claude Code**
1. Type `/mcp`
2. Pick **fettwise**, then **Authenticate**
3. A browser tab opens. Sign in to the Fettwise Library and press **Allow**
4. Come back here. Done.

**Claude Desktop or claude.ai (with this plugin)**
1. Open **Plugins** in the sidebar (called **Customize** in older versions) and open **Fettwise**
2. Go to its **Connectors** tab and press **Add** or **Connect** next to Fettwise
3. Sign in to the Fettwise Library and press **Allow**
4. Come back here. Done.

**Claude Desktop or claude.ai (without the plugin)**
1. Plugins → Connectors → **Add custom connector**
2. Name: `Fettwise` · URL: `https://zrvwiqraqgrifgouzqrn.supabase.co/functions/v1/fettwise-mcp`
3. Press **Connect**, sign in to the Fettwise Library, press **Allow**

**ChatGPT**
1. Settings → Apps & Connectors → add a custom connector with the same URL
2. Sign in and press **Allow**

## Good to know
- Only the Fettwise account that signs in gets access. Sharing a login breaks the Fettwise Terms.
- Disconnect any time at https://library.fettventures.com/oauth/apps/
- If a membership ends, premium items lock straight away; everything already on their computer stays theirs.
