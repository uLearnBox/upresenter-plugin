---
name: create-live-quiz
description: "Create a uPresenter Live quiz that a class plays live, each player joining with a code on their own phone or laptop, from a topic, notes or the question slides of an existing presentation; then publish it and give the teacher the link that opens the host screen and its join code. Use when the user wants a live class quiz, a game-show style quiz for the classroom, a quiz students join with a code, a review game to host, or wants to play a presentation's questions live; also to give a Live quiz as self-paced practice or homework to a class with a deadline, to read how a live game, practice or exam went (scores, hardest questions, who needs help), to build a quiz from the question bank, and to keep Live class rosters, in any language (for example tạo quiz Live cho lớp, trò chơi trắc nghiệm có mã tham gia, giao bài luyện tập có hạn nộp, xem kết quả lớp chơi quiz hôm qua, crear un quiz en vivo para la clase, 做一个课堂实时测验, créer un quiz en direct)."
---

# Create and host a uPresenter Live quiz

A Live quiz is separate from a presentation. The teacher opens its host screen on the projector,
players join with a code on their own devices, answer each question against the clock, and see a
leaderboard. The quiz lives in the user's uPresenter account under Live. These tools run on the server
and need **no open editor tab**.

For questions that belong inside a lesson deck (graded by the presentation player, tracked by an LMS)
use `create-quiz` instead. When it is unclear which the user means, ask with the choice picker.

## Ground rules

- **Ask with the host's choice picker, not a paragraph.** When the user must decide (the source, the
  number of questions, a cost), use the host's structured question tool if it has one (for example
  `AskUserQuestion` in Claude Code, `request_user_input` in Codex, or the question picker of the Claude
  and ChatGPT apps), 2 to 4 options with the recommended one first. Only without such a tool give a
  short numbered list and wait.
- Execute uPresenter operations through the `upresenter` MCP tools. Do not substitute browser
  automation or direct HTTP calls unless the user explicitly asks for that method.
- Some hosts keep part of the tools behind their own tool search (`tool_search` in Codex). When a tool
  named here is missing, look it up there by its exact name, then try `searchTools`, `describeTool` and
  `callTool`. Report the missing tool names only after both lookups came back empty.
- Write the questions in the language the user writes in, unless they ask for another one.

## 1. Pick the source

| The user has | Tool |
|---|---|
| A topic, notes, a text or a list of questions | Write the questions yourself, then `createLiveQuiz` |
| A presentation with question slides | `createLiveQuizFromPresentation` with its id (`listPresentations` finds it) |
| A request for uPresenter's own AI to write them | `generateLiveQuiz`, only when the connection lists it |
| Questions already in the question bank | `searchLiveQuestionBank`, then `createLiveQuizFromBank` with the chosen ids in order |

`generateLiveQuiz` spends credits of the user's account. Use it only when the user asks for it and
agrees to the cost; writing the questions yourself costs nothing and gives the same quiz.

To change or replay a quiz the user already has, find it with `listLiveQuizzes`.

## 2. Write the questions (for `createLiveQuiz`)

Ask how many questions if the user did not say; 10 is a good default for a class game. Each question
takes `type`, `question`, an optional short `explanation` shown after the answer, and the fields of
its type:

| `type` | Fields | Rules |
|---|---|---|
| `multiple_choice` | `options: [{text, correct}]` | 2 to 8 options, exactly one correct |
| `multiple_response` | `options: [{text, correct}]` | 2 to 8 options, at least one correct |
| `true_false` | `answer: true` or `false` | `question` is the statement |
| `short_answer` | `acceptedAnswers: [...]` | every spelling that counts, up to 10 |
| `reorder` | `itemsInOrder: [...]` | 2 to 10 items, written in the right order |
| `fill_in_blanks` | `text` | each blank written as its answer in brackets: `Water boils at [100] °C.` |
| `matching` | `pairs: [{left, right}]` | 2 to 10 pairs, no side repeated |

What makes a good live game:

- Short questions that fit a projector and can be read in a few seconds; options under about 60
  characters. A question is at most 1000 characters, an option or answer at most 300.
- Mostly `multiple_choice` and `true_false`, which play fastest, with a few of the other types for
  variety. Four options is the usual number for multiple choice.
- Wrong options that are plausible, no "all of the above", no two options that mean the same thing,
  and options that are all unique.
- One idea per question, in a sensible order from easy to harder.

## 3. Create and check

Call `createLiveQuiz` once with the title and every question. It returns the quiz id, how many
questions it holds and `issues`. A question Live cannot grade is left out and listed there with its
number and reason.

- Tell the user plainly which questions were left out and why. Do not call `createLiveQuiz` again to
  fix them: that makes a second quiz. Offer to fix them in the quiz editor (`editorUrl`), or, if the user
  prefers, create a corrected quiz and tell them the first one can be deleted from their Live quizzes.
- From a presentation, `skipped` lists the slides whose question type Live cannot play (essay, slider,
  label, hotspot, surveys) by slide number. Report them.

## 4. Publish, then host

- `publishLiveQuiz` makes the current questions the published version that practice links and
  assignments play. Hosting a live game does not need it; publish when the user wants to share or
  assign the quiz, or asks for it.
- `startLiveSession` returns `hostUrl` and `joinUrl`. Tell the user to open `hostUrl` on the screen the
  class sees: it opens the game room and shows the join code. Players open `joinUrl` and type the code.
  The teacher starts the game from the host screen when everyone has joined. Nothing starts until the
  user opens the link.

## 5. Report

Give the quiz title, the number of questions (and any left out), and the links: `editorUrl` to review
or edit it, `hostUrl` to play it live, `joinUrl` for the players.

## 6. Give it as practice or homework

`createLivePractice` makes a link students play alone on their own device, at their own pace. It
returns `studentUrl` and `code` to share with the class, and `resultsUrl` for the teacher.

- `closesAt` is the deadline and `opensAt` the start, both ISO 8601 date-times with the user's time zone
  (`2026-12-18T17:00:00+07:00`). Work out the date from what the user says ("Friday 5 pm") and the
  current date, and say the exact date back to them. A time without its zone is refused: ask the
  user's time zone when you do not know it. Leave both out for a link that stays open.
- `kind` is how it runs. Choose with the user when they care; otherwise keep the default `practice`.

| `kind` | Students |
|---|---|
| `practice` | play every question once, then get a second chance at the wrong ones |
| `goal` | play reshuffled rounds until a target number of right answers or minutes |
| `mastery` | replay the still-wrong questions until most are right |
| `review` | play at most 10 questions, the least remembered first |

To give it to one class, pass `classId` from `listLiveClasses` (`nameContains` finds one by name): a Live class roster, or a uPresenter
class written `up:<id>`. Students pick their name from the class list, and once the first student
finishes, the quiz joins that class's lessons and its results its report (`manage-classes`). Without a
class anyone with the link can play.

A practice plays the quiz's published version, so publish a new or changed quiz first
(`publishLiveQuiz`). `listLivePractices` lists the user's practice links with how many students started
and finished, newest first; pass `quizId` or `classId` to see only one quiz's or one class's.

## 7. Read the results

| The user asks about | Tools |
|---|---|
| A game hosted live | `listLiveSessions` with the quiz id, then `getLiveSessionReport` with its `roomId` |
| A practice link | `listLivePractices` (with `quizId` or `classId` to narrow it), then `getLivePracticeResults` with the practice id |

The list tools return 25 items by default with `total` and `hasMore`; pass `offset` (and `limit`, up to
50) for the next page rather than assuming the first page is everything.

Both reports give each question's text and how many got it right (`hardestQuestions` lists the
weakest, by number) and each student's score, `score10`, level (T, H or C, Vietnamese Circular 27)
and `wrongQuestions`. When several rooms match ("yesterday's game"), pick by `startedAt` and say which
one you read; ask only when you cannot tell.

- Answer the user's question first, in a few lines: the class average, the two or three hardest
  questions with their text, and the students who need help. Do not paste the whole table unless asked.
- Offer a useful next step: a short follow-up quiz on the weak questions (`createLiveQuiz`), or a
  `mastery` practice of the same quiz.
- The reports hold students' names and results. Use them only for what the user asked, and do not
  repeat them anywhere else. The full report and the Circular 27 and 22 Excel exports are at
  `reportUrl` and `resultsUrl`.

## 8. Class rosters

Live classes are simple rosters (a class number and a name per student) that players pick their name
from, so reports follow the school's list; students need no account. uPresenter classes (students with
accounts) belong to `manage-classes`, and `listLiveClasses` lists both.

- `listLiveClasses` lists them with their student counts (`nameContains` to find one);
  `getLiveClassRoster` reads one Live roster, and `getClass` the students of an `up:` class.
- `createLiveClass` takes `name`, optional `grade` and `schoolYear`, and `students` (up to 200, each with
  `number` and `name`); `addLiveClassStudents` adds more. Check the list with the user before creating.

## 9. Exams

`listLiveExamRooms` lists the user's exam rooms; `getLiveExamRoomResults` reads one room: count,
average, median, lowest and highest, section averages and each candidate's score. Exams are built and
run in the app; report and summarise their results as in step 7.

## What the tools cannot do

Point the user to the quiz editor (`editorUrl`) for these, and never pretend:

- pictures, audio or video on questions, time limits and points per question, themes and game modes;
- the other Live question types (drawing, word search, crossword, memory game and other activities);
- adding bank questions to a quiz that already exists (`createLiveQuizFromBank` makes a new one);
- building exams, changing or removing roster students, deleting a class;
- adding or changing questions of a quiz that already exists, deleting a quiz;
- running the game itself (moving between questions, pausing), notes on a student's result, and the
  Excel exports of reports.
