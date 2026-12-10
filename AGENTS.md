# uPresenter plugin: agent instructions

This plugin connects the assistant to the user's uPresenter account through the MCP server
`upresenter` (`https://mcp.ubetas.com/mcp`, OAuth sign-in). Read this file once, then follow the
skill that matches the task.

## Before any editing: the editor tab must be open

Editing and reading tools (`addSlide`, `setShapeText`, `getPresentationState`, ...) act on a
presentation that the user has open in a uPresenter editor tab. They fail without one.

1. Call `listOpenEditorContexts`. If a presentation is open, use it. If several editors are open,
   pass the `sessionId` of the right one to every tool.
2. If none is open, ask which presentation to use. For an existing one call `listPresentations`
   and give the user its editor link. For a new one call `getNewPresentationLink` (with the
   `templateId` of the chosen template, or for a fluid or blank deck the link it returns for that
   kind) and give the user that link.
3. Ask the user to open the link and keep the tab open, then call `listOpenEditorContexts` again
   until the editor appears. Do not start editing before it does.

`listPresentations`, `listTemplates`, `listThemes` and `getNewPresentationLink` work without an
editor, and so do the account-level tools: uPresenter Live (quizzes, games, practice, rosters, question
bank, exam results; see `create-live-quiz`), classes (see `manage-classes`), and managing saved
presentations: rename, copy, trash, sharing, export links and learner reports (see `manage-library`).

## Which skill for which task

| Task | Skill |
|---|---|
| New presentation, lesson, pitch or report (fixed slides or fluid) | `create-presentation` |
| Quiz, test, knowledge check, scoring and results inside a presentation | `create-quiz` |
| Live class quiz that players join with a code, a deck's questions played live, a practice link, the question bank, Live rosters, or how a game, practice or exam went | `create-live-quiz` |
| Classes: create, invite students, give lessons to a class, class and student progress | `manage-classes` |
| Rename, copy, trash or restore a presentation, share it by link, export SCORM/xAPI/HTML5, learner results | `manage-library` |
| Change an existing deck: wording, order, layout, styling, undo, act on reviewer comments | `edit-presentation` |
| Translate or adapt a deck to another language or locale | `localize-presentation` |
| Audit a deck and report what to fix, without changing it | `review-presentation` |
| Slide transitions, shape animations, looping media, self-running decks | `add-motion` |
| Games: quiz show, escape room, timers, lives, variables, branching | `build-game` |
| Reveals, tabs, flip cards, hotspots, events, actions, conditions | `design-interactions` |
| Completion and success criteria, attempts, resume, player buttons and mode | `configure-player-tracking` |
| Fluid (responsive, scrolling) lessons | `build-fluid-lesson` |

A request often needs two: build the deck with `create-presentation`, then `create-quiz` or
`build-game`. Finish with `review-presentation` (or the `reviewSlides` and `getSlideImage` check
the skills describe) before telling the user it is done.

## What the tools cannot do

Say so plainly, point the user to the uPresenter editor, and never pretend:

- narration (only through `addNarration` when the connection lists it), music generation, version history, speaker notes, image alt text, video captions;
- export to PowerPoint, PDF or video (SCORM, xAPI and HTML5 links: `manage-library`), inviting
  collaborators and passwords;
- account, plan, credit and billing settings, teams and licences, deleting anything for good.

AI image generation is available only when the connection lists `generateShapeImage`. Do not convert a fixed deck to fluid with
`setLayoutType`: choose a fluid template instead.

## Ground rules

- Execute uPresenter operations through the `upresenter` MCP tools. Do not substitute Computer Use,
  browser automation, DOM scripts or direct HTTP calls unless the user explicitly requests that method.
- Some hosts load only part of the MCP tools up front and keep the rest behind their own tool search
  (`tool_search` in Codex). When a required tool is missing, first look it up there by its exact name
  (for example `listTemplates`, `insertTemplateSlides`) and use it once it loads; then try
  `searchTools`, `describeTool` and `callTool`. Stop and report incomplete MCP tool discovery, with the
  missing tool names, only after both lookups came back empty. A successful sign-in does not prove that
  tools loaded; do not ask the user to sign in again without an authentication error. An absent editor
  requires the user to open the editor link, not a switch to browser automation.
- Use only the tools the server lists; the tool names in the skills are exact.
- When the user must choose (template, style, game, language, cost), use the host's structured question
  tool (`AskUserQuestion` in Claude Code, `request_user_input` in Codex) with 2 to 4 options and a
  recommended first option; fall back to a numbered list only when there is no such tool.
- Codex and ChatGPT connect to a lean profile (`?tools=lean`): about 29 core tools plus the gateway tools
  `searchTools`, `describeTool` and `callTool`. Codex can still defer some of these behind its own
  `tool_search`, and a Codex that is connected to uPresenter as an app gets the full list, mostly
  deferred. When a tool named in a skill is missing, look it up with `tool_search` first, then find it
  with `searchTools`, read its schema with `describeTool` and run it with `callTool`.
- Prefer a designed template over a blank deck unless the user asks for a custom design.
- Run one tool at a time and read each result before the next call.
- Look at slides (`getSlideImage`) after building: no text spilling out of its card, no leftover
  sample text or empty placeholders.
- Report what was built, what was skipped and what the user still has to do in the editor.
