# Florametrics for Claude

**Know if your A/B test win is real, and what to decide.**

Ask Claude about your A/B tests in plain words. Florametrics does the statistics and the validity checks; Claude explains what they say, and you decide.

- "How is the checkout test doing?"
- "Can I trust this result?"
- "We want to roll it out. Does the data agree?"
- "I have a finished test in a CSV. Is the win real?"

## What is inside

- **A connection** to `https://mcp.florametrics.work/mcp`. You sign in to Florametrics and press Allow; nothing is read before that.
- **A skill**, `ab-test-review`, that tells Claude how to read a test: trust before effect, numbers word for word, nothing saved or started without your yes.

There is no code in this plugin, and no hooks.

## Install

You need a Florametrics account. A free one is enough: no card.

**In Claude (web and desktop):**

1. Open Plugins, find Florametrics in Claude's directory and press Add.
2. When Claude asks you to connect it, sign in to Florametrics and press Allow. If it does not ask, open Florametrics among your plugins, look under Connectors and press Connect.

On a Team or Enterprise plan of Claude, an Owner chooses which plugins people see, and adds the connector once for everyone. Each person then connects with their own Florametrics login.

**In Claude Code:** run this in your terminal. If the plugin is not found, update Claude Code and try again.

```
claude plugin install florametrics@anthropic-plugin-directory
```

Then start Claude Code, run `/mcp`, choose florametrics, sign in and press Allow.

**From this repository,** if you do not see the directory: in Claude, open Plugins, press Add, choose Add marketplace and enter `florametrics/claude-plugin`, then choose Florametrics in the list and press Add. In Claude Code:

```
/plugin marketplace add florametrics/claude-plugin
/plugin install florametrics@florametrics
```

Step by step: https://florametrics.work/claude

## What Claude sees

The results of your tests, the validity checks, what our own AI wrote about them, and the names and hypotheses you wrote. The names of your data sources, metrics and segment fields, and how much of your plan is used. For a CSV file, uploaded for Claude or already among your data sources: its column names, the sizes of the groups, values that at least ten rows share, its first and last day, one date as an example when day and month could be swapped, how many users have each metric, and the average of the group without the change. For segments, values that at least 20 users share, such as countries, never emails.

Before a test from a file is started, Florametrics' own AI reads its hypothesis and plan, and its remarks are shown with the summary. They advise and block nothing.

It never sees rows of your users, their ids or emails, or your database's address, login or password. More: https://florametrics.work/ai-notice and https://florametrics.work/privacy

Disconnect at any time in Florametrics: Profile → Connected apps.

## What it does not do

It does not split traffic, does not connect a database from the chat, and does not delete or stop tests.

## Help

support@florametrics.work

Claude is a product of Anthropic. Florametrics is an independent service.
