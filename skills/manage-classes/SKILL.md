---
name: manage-classes
description: "Run a teacher's classes in uPresenter: create and set up a class, share its join code, invite students by email, approve join requests, remove a student, give presentations or Live quizzes to a class, and read how the class and each student are doing (completion, scores, who is behind). Use when the user talks about their class, students, homework, assigning a lesson, a join code, or class progress and results, in any language (for example tạo lớp học, mời học sinh vào lớp, giao bài cho lớp 6A, xem tiến độ của lớp, học sinh nào chưa làm bài, crear una clase, asignar una lección, 创建班级, 布置课程, créer une classe)."
---

# Manage classes

A uPresenter class gathers students who have accounts. The teacher gives it lessons (presentations
and Live quizzes), students open them from their class page, and the class report collects their
results. These tools run on the server and need **no open editor tab**.

## Ground rules

- **Ask with the host's choice picker, not a paragraph.** When the user must decide (which class,
  which lessons, whether to send invitations), use the host's structured question tool if it has one
  (`AskUserQuestion` in Claude Code, `request_user_input` in Codex, the question picker of the Claude
  and ChatGPT apps), 2 to 4 options with the recommended one first.
- Execute uPresenter operations through the `upresenter` MCP tools, never browser automation or direct
  HTTP calls. When a tool named here is missing, look it up in the host's own tool search (`tool_search`
  in Codex), then with `searchTools`, `describeTool` and `callTool`.
- **Find, don't guess, ids.** `listClasses` gives class ids, `getClass` student and lesson ids,
  `listPresentations` presentation ids. When a name matches more than one, ask which.
- **Confirm before anything students see or receive.** Invitations send email; giving or taking away a
  lesson notifies or hides it for the whole class; removing a student takes their access away. Say
  exactly what will happen (class, emails, lessons) and wait for the user's yes before
  `inviteStudentsToClass`, `assignPresentationsToClass`, `removePresentationsFromClass` and
  `removeStudentFromClass`.
- Reports and rosters hold students' names, emails and results. Use them only for what the user asked
  and do not repeat them elsewhere.

## Tasks

| The user wants to | Tools |
|---|---|
| See their classes | `listClasses`, with `nameContains` to find one by name (`archived: true` for archived ones) |
| See one class: students, lessons, join code, pending requests | `getClass` |
| Create a class | `createClass` with `name`, optional `description` and `color` |
| Rename it, change its colour, auto-approve joins, make lessons unlock in order | `updateClass` |
| Archive or bring back a class | `setClassArchived` |
| Let students join | Give them the `joinCode`: they enter it on their Classes page. Or `inviteStudentsToClass` with their emails |
| Approve or decline a request to join | `answerClassJoinRequest` with the `userId` from `getClass` |
| Remove a student | `removeStudentFromClass` |
| Give presentations to a class | `assignPresentationsToClass` with ids from `listPresentations` |
| Give a Live quiz to a class | `createLivePractice` with the quiz and `classId: "up:<classId>"` (see `create-live-quiz`). Share its `studentUrl` with the class: the quiz joins the class's lessons once the first student finishes |
| Take lessons off a class | `removePresentationsFromClass` with the `lessonId` values from `getClass` |
| How the class is doing | `getClassReport` |
| How one student is doing | `getClassStudentReport` |
| How one presentation went, slide by slide | `getPresentationReport` with its id and the `classId` (see `manage-library`) |

## Setting up a class

1. `createClass`. Tell the user the class name, its `joinCode` and `classUrl`.
2. Ask how students should join: the join code (no emails sent, students need a uPresenter account) or
   invitations by email. For invitations, collect the emails, show the list, and call
   `inviteStudentsToClass` after the user confirms (at most 100 at a time).
3. Offer to give the class its lessons: list the user's presentations with `listPresentations`, let the
   user choose, then `assignPresentationsToClass`. Report what was added, what was already there and
   anything not found (presentations in the trash or of another account cannot be given).

## Reading results

`getClassReport` gives each lesson's completion rate, average score and pass rate, and for each
student their rates, the lessons they have not finished (`notFinished`) and the ones they finished
without passing (`notPassed`).

- Answer the question first, in a few lines: the class average, the lesson most students struggle
  with, and who is behind. Do not paste the whole table unless asked.
- For one student, `getClassStudentReport` gives each lesson's status, attempts, best and last score.
- Offer a next step: a short Live practice on the weak lesson for the class (`create-live-quiz`), or a
  reminder message the user can send themselves.

## What the tools cannot do

Point the user to the Classes page (`classUrl`) for these, and never pretend:

- class pictures, deleting a class (archive it instead), changing a lesson's attempt limit;
- messaging students, grading by hand, and exporting class reports to a file;
- joining a class as a student.
