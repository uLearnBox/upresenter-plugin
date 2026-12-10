# uPresenter plugin for Claude, Codex, ChatGPT and Antigravity

> **STAGING build.** This package connects to `https://mcp.ubetas.com/mcp`, not to the production server. Use it for testing only.

Install this build from the `staging` branch of the mirror:

```bash
# Claude Code
claude plugin marketplace add https://github.com/uLearnBox/upresenter-plugin.git#staging
claude plugin install upresenter-staging@upresenter-staging
# Codex
codex plugin marketplace add uLearnBox/upresenter-plugin --ref staging
# Google Antigravity
agy plugin install https://github.com/uLearnBox/upresenter-plugin/tree/staging
```

Build and edit interactive presentations, lessons and quizzes in your
[uPresenter](https://upresenter.ai) account from Claude, Codex, ChatGPT or Google Antigravity, and
run live class quizzes, and manage your classes, sharing, exports and reports.

## What it does

The plugin connects your AI assistant to your uPresenter account through the uPresenter MCP
server at `https://mcp.ubetas.com/mcp`. With it the assistant can:

- list your presentations and give you a link to open or create one;
- browse the template gallery and build a deck from a template: it picks a design that fits your
  topic, inserts only the layouts your content needs and fills them with real content, so the
  result looks as designed as the template itself. It builds both kinds of presentation: fixed
  slides, and fluid ones (a scrolling, responsive document of cards) from the fluid templates;
- create and edit slides in the presentation you have open in the uPresenter editor: text,
  lists, timelines, infographics, charts, tables, layouts, styling and interactions;
- add graded quizzes in 14 question types, with scoring, feedback and results slides;
- build games (quiz shows, escape rooms) with timers, lives, variables and branching, and
  interactions such as reveals, tabs and hotspots;
- set up the player: completion and success criteria, attempts, resume, buttons and mode;
- review and summarize an existing presentation;
- create uPresenter Live quizzes, host them, give them as practice to a class, build them from the
  question bank, keep Live class rosters, and read game, practice and exam results;
- run your classes: create them, invite students, give them lessons, and read class and student
  progress;
- rename, copy, trash and restore presentations, share them by link, get SCORM, xAPI or HTML5
  exports, and read learner reports, all without opening the editor.

Thirteen skills teach the assistant how to do this well: `create-presentation` (from a template or
designed from scratch), `create-quiz`, `create-live-quiz`, `manage-classes`, `manage-library`, `edit-presentation`, `localize-presentation` (translate a
deck and adapt it to a locale), `review-presentation` (audit a deck and report what to fix),
`build-game`, `design-interactions`, `add-motion`, `configure-player-tracking` and
`build-fluid-lesson`.
`AGENTS.md` summarizes the workflow for agents that read it (Codex and others).

The tools cannot create exports (PowerPoint, PDF, SCORM) or
classes and reports: do those in the uPresenter editor.

## Install

### Claude Code

```bash
claude plugin marketplace add uLearnBox/upresenter-plugin
claude plugin install upresenter@upresenter
```

Then run `/mcp`, choose `upresenter` and Authenticate. To add only the server, without the skills:
`claude mcp add --transport http upresenter https://mcp.ubetas.com/mcp`.

### Claude (web and desktop)

Open the Connectors and Plugins directory, find uPresenter and click Install, then Connect. To add
the server by hand: Customize, Connectors, Add custom connector, and paste
`https://mcp.ubetas.com/mcp`.

### Codex

```bash
codex plugin marketplace add uLearnBox/upresenter-plugin
```

Then open `/plugins` in Codex, choose uPresenter and install it, and sign in to uPresenter when
asked. The plugin's `.mcp.json` registers the server `upresenter`; to register it yourself, run
`codex mcp add upresenter --url "https://mcp.ubetas.com/mcp?tools=lean"` and then `codex mcp login upresenter`.

Codex and ChatGPT fail or load only part of the tools when a server lists around 110 tools, so the Codex plugin (`.codex-mcp.json`) and the ChatGPT plugin (`mcp.json`) use the lean profile (`?tools=lean`): about 29 core tools plus three gateway tools, `searchTools`, `describeTool` and `callTool`. Codex may still keep some tools behind its own `tool_search` (all of them are deferred this way when uPresenter is connected as an app instead of the plugin), so when a tool is missing the assistant first looks it up with `tool_search`, then finds it with `searchTools`, reads its schema with `describeTool` and runs it with `callTool`. Claude keeps the full list (`.mcp.json`).

### ChatGPT

Open the Plugins directory, find uPresenter and install it, then connect your account.

### Google Antigravity

```bash
agy plugin install https://github.com/uLearnBox/upresenter-plugin
```

The plugin reads `.antigravity-plugin/plugin.json` and registers the server `upresenter` from
`mcp_config.json` (the lean profile). Antigravity signs you in to uPresenter the first time a tool
runs; in the CLI, run `/mcp` and choose Authenticate. Check it with `agy plugin list`. To add only the
server: `agy mcp add --type http upresenter "https://mcp.ubetas.com/mcp?tools=lean"`.

### Updates

- Claude Code: `claude plugin marketplace update upresenter`, then
  `claude plugin update upresenter@upresenter` and `/reload-plugins`. Or turn on auto-update once:
  `/plugin`, Marketplaces, upresenter, Enable auto-update.
- Codex: `codex plugin marketplace upgrade upresenter`, then restart Codex.
- Antigravity: `agy plugin uninstall upresenter`, then run the install command again.
- Claude (web and desktop) and ChatGPT update from their directories.

Connecting opens uPresenter in your browser: sign in if asked, then click Allow. You need a
uPresenter account (a free plan is enough). Editing tools work on the presentation you have open
in an editor tab, so keep that tab open while the assistant works.

## Data and privacy

The plugin sends only what the assistant needs for your request to the uPresenter server:
presentation content and your instructions. It does not read other websites or your files, and
it never sees your password: access is granted with an OAuth sign-in that you can remove at any
time under Connected apps in your uPresenter account settings. See the
[privacy policy](https://upresenter.ai/privacy) and [terms](https://upresenter.ai/terms).

## Support

[upresenter.ai/contact](https://upresenter.ai/contact)

## License

MIT, see [LICENSE](LICENSE).
