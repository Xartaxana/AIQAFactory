# Light test factory 1.2.0

A test factory that works inside your project and your coding agent. You ask for testing in your own words; the factory splits the request into stages, gives each stage tested craft and what it knows about your project, has the result checked by independent checkers, and answers with a verdict, the defects found and what stayed unchecked. It is built for sizeable projects, where the answer must stand on evidence.

## What it does

- **One command, any testing request.** `/qa-factory <request>` in Claude Code, `qa-factory: <request>` in Codex. A harness with no profile works too: one agent leads the stages.
- **Gets to know the project once.** Before the first request it reads the project, asks what it could not find, and keeps the answers with their source. Your answers reach every stage. Only a new answer of yours changes them.
- **Twenty-one pages of testing craft**: from requirements and test design to test code, manual passes, red analysis and reports. A stage reads the pages its work needs.
- **Checks its own result.** Checkers with a fresh context try to disprove the result before you see it.
- **Asks you only what it cannot find out**, and keeps your words.
- **Shows what changed.** At each stage's end it asks git which files changed outside the places you allowed and shows them as one question: keep them, or undo them yourself.
- **Works the same way in every harness.** The agent in your chat leads the stages and gives each one to a subagent with a fresh context.
- **Asks once for permission to write tests**, while it gets to know the project; your answer holds for later requests.
- **Loses no request.** A request that was cut goes on in any chat, a finished one waits for your answers, and the factory reminds you of both.
- **A local dashboard.** `factory dashboard page` writes a page with requests, stages, time and cost, and a page Testing with verdicts, defects, tests and what was not checked.

## What it does not do

- It sends nothing outside your machine by its own step: no merge request, no tracker write.
- It does not guard writes. Your harness's own permission questions do: keep them on. The list of changed files shows only what git reports; `START.md` names what it cannot see.
- It masks secrets in its own records only. A secret typed into a command is not refused.
- It runs no fixed flows yet: every request goes as a free request.
- It is not meant for small projects and small requests: it takes longer and costs more than one agent with one prompt. On one request in a web shop project we measured 4 to 6 times the price (version 1.0.0, stages led by the agent in the chat). For a small question ask your agent directly.
- In Codex the price is shown as unmeasured.
- File names that are not UTF-8 are not shown in the list of changed files (Linux).

## Install

You need: git in the project (without it the list of changed files is not shown) and a coding agent. The package holds executables for Windows, Linux and macOS, amd64 and arm64; they are not signed, and only the Windows and Linux amd64 ones have been run by us. Nothing else is installed.

1. In a folder your harness may read, for example next to the project: `git clone --branch v1.2.0 https://github.com/Xartaxana/AIQAFactory`. The factory is the folder `package/`; its program is `package/bin/<os>-<arch>/factory` (`factory.exe` on Windows), called `factory` below.
2. Compare the digest `factory install --digest` prints with `digest.txt` and with the one in the text of the release.
3. `factory install --project <your project> --trust-sha256 <digest>`
4. Follow `.light-factory/factory/START.md`: print the entry line and the command for your harness and place them. You may ask the agent in your chat to do steps 3 and 4; the digest you give yourself.

Everything the factory keeps is in `.light-factory/` of your project. To remove it, delete that folder, the command file and the line it added to `CLAUDE.md` or `AGENTS.md`.

# What changed in 1.2.0

A request no longer gets lost between chats: a cut one is taken up where it stopped, a finished one with open questions waits for your answers, and the factory reminds you of both.

## What is new

- **A request that was cut goes on.** Say in a new chat, in your own words, that you want to go on; no number is needed. The factory looks at what the cut step left behind, finishes that step and only then judges it. Before, the half-done step was judged as if it were done.
- **A new request is compared with the unfinished ones.** When there are some, the agent goes on with the one you mean or starts a new one, and says which.
- **A reminder of unfinished requests**, once in seven days, when a new request begins: what waits and for what, and three ways out: answer now, answer later, close it. Ask the agent to remind you more often, less often or never.
- **Open questions come as one list with the finished answer.** Answer all, some or none. "Later" keeps the request waiting, for a month if you like, and any chat takes your answers. They go into the same request: a defect or a check may be added and the verdict may change. Before, short answers could start a whole second request.
- **A Testing page in the dashboard**, beside the cost page: per request the verdict, the defects with their severity and who confirmed them, the tests by level, what was not checked and what it waits for, and the open questions. Requests of earlier versions show what their records hold.

## What is better

- Severity weighs both the harm and how probable it is in real use, on any scale, your project's own included, with the reason in the same line. A grave fault that a person hardly reaches goes one step down.
- The steps of a defect are what a person does. A fault that does not come out by hand is still reported, and its title says so.
- The time you take to answer is shown as waiting, whole, and no longer as work of the factory.
- The cost of every chat that worked on a request counts to it.
- A test command that opens a report or waits for a key no longer holds a stage.
- Two more places to look for defects: a connection that breaks with no answer, and a session that ends in the middle.
- A reply that is exactly one of the offered words counts as that choice.

## What is gone

- The code of the fixed story flow, which no request could reach.

## Before you update

- Update when no stage is running. If the installer says "Access is denied", wait until no stage runs and repeat the same command with `--after-cut`.
- Open requests need not be ended: version 1.2.0 takes up the ones 1.1.0 left.

## After you update

- Run `factory host_adapter register --print --profile <id>` again, with the same `--name` if you gave one, and put the new entry line and command file in place of the old ones.
- The first question about changed files in a request begun before the update also lists these two files. That is the update itself.
- In a request begun before the update, the cost of a chat that neither began nor ended it is not counted.
