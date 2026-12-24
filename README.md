# PoliteReach for X: plugin for Claude, ChatGPT and Codex

Run X (Twitter) DM outreach from your own X accounts by talking to Claude. Claude finds and researches people, writes every DM and tweet in your voice, and decides what to answer. [PoliteReach](https://politereach.com) does the X work on its servers: it sends your approved DM sequences inside each account's own daily cap, warm-up, pacing and sending hours, checks for a reply before every follow-up, reads threads and posts scheduled tweets.

The plugin has two parts:

- **A connector** to the PoliteReach for X MCP server at `https://mcp-x.politereach.com/mcp`. You sign in with your PoliteReach account (OAuth). No API key is stored in this plugin.
- **Skills** that teach Claude the PoliteReach for X workflows: what to read first, what to ask you, and when to stop and wait for your approval.

You need a PoliteReach account with at least one X account connected.

## Install

### Claude Code

```text
/plugin marketplace add RathodDeven/politereach-x-plugin
/plugin install politereach-x@politereach-x
```

Then run `/mcp`, choose `politereach-x` and sign in.

### claude.ai, Claude Desktop and Cowork

1. Go to **Customize > Plugins > Add > Add marketplace**, choose **Add from a repository**, and enter `RathodDeven/politereach-x-plugin`.
2. Install **PoliteReach for X**.
3. Open the plugin's **Connectors** tab and connect it with **Continue with your PoliteReach account**.
4. In **Manage marketplaces**, turn on **Sync automatically** so new skill versions arrive by themselves.

The plugin is not listed in Anthropic's plugin directory yet. Until it is, use the marketplace above.

Then say "Set me up on PoliteReach for X" to go through your X account, your outreach skill and the routines.

### Connector only

To use the tools without the skills, add a custom connector with the URL `https://mcp-x.politereach.com/mcp` and sign in. The `x_setup_guide` tool then serves the same setup and routine instructions the skills carry.

### Use in ChatGPT

ChatGPT needs two parts, both added on chatgpt.com: the PoliteReach for X connector (the tools) and the PoliteReach for X skills plugin (the instructions). Developer mode is not needed.

**1. Add the connector**

1. Open **Plugins** in the sidebar, then **Add > Add custom MCP server**.
2. Fill in every field:
   - Name: `PoliteReach for X`
   - Description: leave blank (optional)
   - Connection URL: `https://mcp-x.politereach.com/mcp`
   - Authentication: OAuth
   - Tick **I understand and want to continue**.
3. **Create as a plugin**, then **Connect** and sign in with your PoliteReach account.

On Business, Enterprise and Edu, an admin may have to do this step or allow it first. With the connector alone you already have every tool: say "Set me up on PoliteReach for X" and the `x_setup_guide` tool serves the same setup and routine instructions the skills carry, in their ChatGPT wording.

**2. Add the skills**

1. Get the skills ZIP, `politereach-x-skills.zip`, from [PoliteReach](https://politereach.com/contact/). Don't unzip it.
2. **Plugins > Add > Upload plugin archive**, choose the ZIP, then **Add plugin**.
3. On the PoliteReach for X skills page, select **Connect**.
4. In a new chat, type `Set me up on PoliteReach for X.`

The ZIP holds this repository's skills, reworded only where ChatGPT differs from Claude (generated, never hand-copied). It holds no connector on purpose: a plugin ZIP with one imports as "Open in desktop app" only. It is named `politereach-x-skills` because ChatGPT refuses an upload whose name is already taken.

**Updates.** An uploaded ZIP is a copy and does not update itself, and ChatGPT has no "upload new version". To update the skills, delete the PoliteReach for X skills plugin, then upload the new ZIP. The connector's tools update by themselves.

**Your own outreach skill.** The skill builder hands it to you as its own small plugin ZIP, "(company)-politereach-x-skill.zip". Add it the same way (Upload plugin archive). Loose skill uploads (Plugins > Skills) are Business, Enterprise, Healthcare and Edu only; a skill inside a plugin works on every plan.

**Differences from Claude.**

- ChatGPT scheduled tasks cannot load a skill, so each routine carries a short MY VOICE block (from your outreach skill) in its prompt. Changing your voice means updating each task.
- A task may pause until you review an action that sends or changes data; draft mode (the default) makes that rarer. Claude can set tools to "always allow"; ChatGPT documents no such setting.
- Active tasks are limited by plan: Free and Go 3 (at most daily), Plus 5, Business and Edu 10, Pro and Enterprise 15. All six routines need 6.
- If a task says the PoliteReach for X tools are missing, run that routine's prompt in a chat when you want it to run.
- No hooks, slash commands or agents; only the skills and the connector.

**What was tested.** The flow above was measured on the PoliteReach LinkedIn plugin on a Free ChatGPT account (December 2026): a skills-only ZIP connects on chatgpt.com, a ZIP with a connector does not, the custom MCP server needs no Developer mode, and a same-name upload is refused. It has not been tried with PoliteReach for X yet.

**Directory listing.** PoliteReach for X is not in ChatGPT's plugin directory. A listing needs OpenAI's review (a verified domain and a demo video), and uses a separate package with the connector inside.

Sources: [Plugins in ChatGPT](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt), [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt), [Scheduled tasks](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt), [Plugin packaging](https://developers.openai.com/plugins/build/plugins).

### Use in Codex

```text
codex plugin marketplace add RathodDeven/politereach-x-plugin
```

Then install **PoliteReach for X** from the plugin list. Codex reads `.agents/plugins/marketplace.json` ([Codex plugins](https://developers.openai.com/codex/plugins/build)). To add only the connector:

```text
codex mcp add politereach-x --url https://mcp-x.politereach.com/mcp
codex mcp login politereach-x
```

### Notes for every app

- The routine skills (`answer-replies`, `keep-outreach-going`, `book-agreed-calls`, `schedule-posts`, `keep-warm-conversations`, and the morning check in `get-started`) ask your app to create a recurring scheduled task. If your app cannot schedule tasks, run them by hand.
- `book-agreed-calls` needs a calendar connector in the same app (Google Calendar, or Microsoft 365 / Outlook calendar) with its list-events and get-event tools allowed. Without it, it records who agreed but cannot tell who booked, so it sends no nudges.

## Skills

| Skill | What it does |
|---|---|
| `using-politereach` | The overview: what to connect for each job (an X account, credits, a calendar for bookings, scheduled tasks), which skill does what, and every tool with its safety rule. |
| `get-started` | Connects the connector and your X account (cookie import by default), checks the account really works, and reads back its own cap, warm-up and hours. Also the read-only morning check. |
| `outreach-skill-builder` | Interviews you about your company, ICPs and writing voice, then builds your own outreach skill, "(company)-politereach-x-skill", that every other workflow writes with. |
| `start-outreach` | From handles, a source, warm leads or a second attempt: researches each person, writes the whole DM sequence, shows it to you and launches on your yes. |
| `keep-outreach-going` | Keeps a running campaign fed from your Prospects pool, a day's cap at a time. Can run on a schedule. |
| `answer-replies` | Finds every reply waiting on you, drafts answers, sends the ones you approve, and records how each conversation went. Can run on a schedule. |
| `book-agreed-calls` | Matches bookings on your calendar to the people who agreed to a call, follows up on the pace you set (nudges, then one polite close), and after the call asks how it went. Can run on a schedule. |
| `keep-warm-conversations` | Plans the next few touches for people already in conversation (agreed, no-show, call done, proposal sent), records where each deal stands, logs email, WhatsApp and call touches, and works the daily list of who is due. Can run on a schedule. |
| `schedule-posts` | Writes tweets in your voice and schedules them on your accounts. Can run on a schedule. |
| `organic-growth` | Builds each account's watchlist of people to engage with in public, reads their fresh posts, drafts replies and quotes in your voice for the Reply desk (you post them by hand), and reads your own post stats. |
| `pipeline-check` | Daily digest, campaign progress, outcomes, the follow funnel, warm leads, credits and your do-not-contact list. |
| `queued-messages` | Shows what goes out soon and fixes or holds queued wording before it is sent. |

## How it behaves

- **You approve before anything is sent.** Every tool that sends, imports, posts or writes previews first. A scheduled routine acts only in the mode you chose when you set it up, and every routine drafts by default.
- **Text is written ahead.** PoliteReach sends the words you approved and stored; it runs no model and never writes messages on its own.
- **Limits belong to each account.** Each X account has its own daily DM cap, warm-up ramp, pacing and sending hours, set on the PoliteReach Accounts page. Claude reads them and never raises them on its own.
- **A like before the first DM, by default.** A new strategy likes their latest original tweet a day before the opener (skipped when there is none or the day's like budget is used, and the opener still goes). Following them first is opt-in. These steps never reply to or quote anything.
- **Warm leads are a list only.** New followers and people who reply to your tweets are shown to you; nothing DMs them unless you pick them.
- **No X passwords or cookies in chat.** You connect an account by importing its cookies on PoliteReach's own page (https://app-x.politereach.com/accounts/login), or with the live browser sign-in there. Never paste them into a chat.
- **Your own X accounts only.** The do-not-contact list is checked before every import and every send.

## Data and privacy

This plugin contains only instructions and a connector address. It runs no code on your machine. When you use it, Claude sends the following to PoliteReach at `mcp-x.politereach.com`:

- X handles of people you ask about, and the DMs and tweets you approve.
- Your decisions on replies (outcomes, notes).
- For `keep-warm-conversations` only: follow-up steps you approve, deal stages and notes, a person's email address when you save one, and a one-line note of each email, WhatsApp or call touch you log. PoliteReach never connects to your mailbox and never sends email.
- For `book-agreed-calls` only: the name, email, event id, start time and description of external attendees on your calendar booking events, read by Claude through your own calendar connector, so PoliteReach can match them to the people you messaged. PoliteReach never connects to your calendar.

Profile and tweet lookups and prospect sourcing use lookup credits from your workspace's monthly allowance.

- Privacy policy: https://politereach.com/privacy/
- Terms of service: https://politereach.com/terms/

## Support

- Contact: https://politereach.com/contact/
- Plugin issues: https://github.com/RathodDeven/politereach-x-plugin/issues

## License

The files in this repository are MIT licensed. See [LICENSE](LICENSE). The PoliteReach service is covered by its own terms.
