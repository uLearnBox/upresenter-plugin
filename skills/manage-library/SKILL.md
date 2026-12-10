---
name: manage-library
description: "Look after the user's uPresenter presentations without opening the editor: rename, duplicate, move to the trash and restore, turn the public link on or off and set who may view it, get a download link to export as SCORM, xAPI or HTML5, and read a presentation's learner report (who took it, scores, hardest questions). Use when the user asks to rename, copy, delete, restore, share, publish, export or download a presentation, or how learners did on it, in any language (for example đổi tên bài giảng, nhân bản bài, xoá bài, chia sẻ link bài giảng, xuất SCORM, xem kết quả học viên, duplicar la presentación, exportar a SCORM, 分享演示文稿, 导出 SCORM, partager la présentation)."
---

# Manage presentations

These tools work on the user's saved presentations and need **no open editor tab**. To change what is
on the slides, use `edit-presentation` instead.

## Ground rules

- Execute uPresenter operations through the `upresenter` MCP tools, never browser automation or direct
  HTTP calls. When a tool named here is missing, look it up in the host's own tool search (`tool_search`
  in Codex), then with `searchTools`, `describeTool` and `callTool`.
- Find the presentation with `listPresentations` (or `listTrashedPresentations` for one in the trash).
  When a name matches more than one, ask which with the host's choice picker.
- **Confirm before** moving a presentation to the trash, and before turning its public link on or
  changing who may open it: say what will change and wait for the user's yes.

## Tasks

| The user wants to | Tool |
|---|---|
| Rename a presentation | `renamePresentation` (an open editor shows the new name at once) |
| Make a copy | `duplicatePresentation`, optional `name`; give the copy's `editorUrl` |
| Delete it | `movePresentationToTrash`. It can be restored; nothing is deleted for good |
| Find or bring back a deleted one | `listTrashedPresentations`, then `restorePresentation` |
| See how it is shared | `getPresentationSharing`: the public link, sign-in or name requirements, whether a password is set, and the people it is shared with |
| Share it by link | `setPresentationSharing` with `isPublished: true`; `requireLoggedInUsers` or `requireAnonymousInfo` to control who may open it. Give the public link it returns |
| Stop sharing it | `setPresentationSharing` with `isPublished: false` |
| Export it for an LMS or a website | `getPresentationExportLink` with `format` (`scorm2004` by default, `scorm12`, `xapi`, `html5`) |
| How learners did | `getPresentationReport`, optionally with a `classId` from `listClasses` |

## Exports

`getPresentationExportLink` returns a download link. Tell the user to open it in a browser where they
are signed in to uPresenter: the file is built and downloaded there, and exports need a plan that
includes them. Ask which LMS they use when they do not say: SCORM 2004 suits most, SCORM 1.2 older
ones, xAPI an LRS, HTML5 a website.

## Learner reports

`getPresentationReport` gives the totals (learners, attempts, completion, average score), each learner's
result and best score, each slide's views and question scores, and `hardestQuestions`. Answer the
question first, in a few lines (average, hardest questions, who did not pass), then offer a follow-up:
a revision quiz on the hard questions (`create-live-quiz`) or improving those slides
(`edit-presentation`). Reports hold learners' names and results: use them only for what was asked.

## What the tools cannot do

Point the user to the app for these, and never pretend:

- deleting for good or emptying the trash, folders;
- inviting collaborators, setting a password, embedding codes and LMS-specific settings;
- PDF, PowerPoint and video export.
