# Light test factory 1.3.0

A test factory that works inside your project and your coding agent. You ask for testing in your own words; the factory splits the request into stages, gives each stage tested craft and what it knows about your project, has the result checked by independent checkers, and answers with a verdict, the defects found and what stayed unchecked. It is built for sizeable projects, where the answer must stand on evidence.

## What it does

- **One command, any testing request.** `/qa-factory <request>` in Claude Code, `qa-factory: <request>` in Codex. A harness with no profile works too: one agent leads the stages.
- **Gets to know the project once.** Before the first request it reads the project, asks what it could not find, and keeps the answers with their source. Your answers reach every stage. Only a new answer of yours changes them.
- **Thirty-three pages of testing craft**: from requirements and test design to test code, manual passes, red analysis and reports. A stage reads the pages its work needs.
- **Checks its own result.** Checkers with a fresh context try to disprove the result before you see it.
- **Asks you only what it cannot find out**, and keeps your words.
- **Shows what changed.** Before the answer closes it asks git which files changed outside the results the plan names and shows them as one question: keep them, or undo them yourself.
- **Works the same way in every harness.** The agent in your chat leads the stages and gives each one to a subagent with a fresh context.
- **Asks once for permission to write tests**, while it gets to know the project; your answer holds for later requests.
- **Loses no request.** A request that was cut goes on in any chat, a finished one waits for your answers, and the factory reminds you of both.
- **Stops when you say so.** `factory stop` halts it in your project, and every request stops at a ceiling of work time and steps to ask whether to go on.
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

1. In a folder your harness may read, for example next to the project: `git clone --branch v1.3.0 https://github.com/Xartaxana/AIQAFactory`. The factory is the folder `package/`; its program is `package/bin/<os>-<arch>/factory` (`factory.exe` on Windows), called `factory` below.
2. Compare the digest `factory install --digest` prints with `digest.txt` and with the one in the text of the release.
3. `factory install --project <your project> --trust-sha256 <digest>`
4. Follow `.light-factory/factory/START.md`: print the entry line and the command for your harness and place them. You may ask the agent in your chat to do steps 3 and 4; the digest you give yourself.

Everything the factory keeps is in `.light-factory/` of your project. To remove it, delete that folder, the command file and the line it added to `CLAUDE.md` or `AGENTS.md`.

# What changed in 1.3.0

The dashboard shows what the testing gave, what it cost and how well the factory worked, and stays readable after months of work. The report has a sample form, a delivery word that follows a rule, and the regression to run.

## What is new

- **The Testing page as a tester reads it.** A request by its short name, a traffic light and a test pyramid, the tests by level, the bugs worst first with coloured severity, the open questions with what each waits for.
- **Three measures of the test runs**: how many tests passed at the first attempt, how many launches repeated the same thing, how many results flipped with nothing changed.
- **A Factory page in three blocks**: what has to be fixed in the factory itself, what the factory still needs from your project (an account, a fact, the form of a document) and how it manages until then, and the quality of the work: what was sent back and why, what was let through with something missing.
- **Trends**, by week, for the last 12 weeks and over the whole project: bugs found, the first-attempt pass rate, spend, the orchestrator's share, hand-ins returned, work let through with something missing.
- **An archive.** The page shows every open request and the five last closed ones; the others are names folded by month. Ask the agent to move a request in or out, or run `factory dashboard archive <id>` and `factory dashboard show <id>`. The sums on a page are of the requests it shows.
- **Your own documents.** Onboarding asks which documents the project wants from a task, when, and in which form; the plan names them and the report follows your form.
- **The cost of a request run in Codex**, and list prices of the latest Claude, OpenAI, Gemini and DeepSeek models. A price that depends on the hour is shown as a range.
- **Twelve more pages of testing craft**, thirty-three in all: accessibility, background processes, command-line programs, compatibility, concurrency, data migrations, event-driven systems, localization, testing with no environment at hand, performance, privacy and security. A stage reads the pages its work needs.
- **An emergency stop.** `factory stop` halts the factory in your project: every command but `factory free status`, `factory journal tickets`, `factory version`, `factory install` and `factory stop` is refused, and a stage at work ends its turn at its next command. `factory stop --lift` lets it work again. An agent runs either only when you ask.
- **A ceiling per request.** A request stops before its next step after about 5.5 hours at work or 110 steps and asks whether to go on; the wait for your answer is not counted. `factory free status --task <id>` shows what is spent, and `factory free ceiling --set` changes the numbers for the project or one request. You can answer "go on" with your own words, and every later step follows them.

## What is better

- Every request that tests a product gets a delivery word, and the word follows from the bugs, their severity and what was left unchecked. Medium and low bugs alone do not make "not ready"; they stand beside the word.
- Every report lists the regression to run, counted from the change the task made.
- The report has a sample form; the form your request or project sets still wins.
- A bug's confirmation says who saw it. A test marked as a known fault counts as failed.
- When the system refuses to run the factory's program, the agent asks you once, with the system's own words, and never lifts the block itself.
- What fits no list of the factory (a kind of fault, a scope, a verdict that cannot be given) is kept in its own words and never dropped or refused for being unfamiliar.
- Documents, the report and the dashboard are in English until you ask for another language; the chat stays in yours.
- You are asked about changed files once, before the answer closes, and only about changes outside the results the plan names; those results are listed at the end, and a deleted file is always asked about.
- The report names the build under test in the product's own words, or says the product names none.
- Acts that can harm what nobody asked to touch (deleting or rewriting files, a second copy of the product, writing to a shared stand, stopping a process) wait for your word; a ticket or a document never gives it.
- A secret written on the line after its name is hidden too, wherever the factory prints it; a record that splits such a pair over two lines is refused like a one-line pair.
- A request's status says "reply used" only of a reply a step really received; a later reply that reached no step is shown as your words, not yet taken in.

## After you update

- Update when no stage is running.
- Run `factory host_adapter register --print --profile <id>` again, with the same `--name` if you gave one, and put the new entry line and command file in place of the old ones.
- Once the new version has written a line of what it still needs, version 1.2.0 cannot read `.light-factory/knowledge.yaml`. If you go back to it, do not move that file aside: it holds what the factory knows of your project. Update again instead.
- Requests of earlier versions show what their records hold; trends fill as the work goes on.
- If you stopped the factory with `factory stop`, the update still installs and keeps the stop until you lift it.
