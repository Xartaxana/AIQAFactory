# Light test factory 1.0.0

A test factory that works inside your project and your coding agent. You ask for testing in your own words; the factory splits the request into stages, gives each stage tested craft and what it knows about your project, has the result checked by independent checkers, and answers with a verdict, the defects found and what stayed unchecked. It is built for sizeable projects, where the answer must stand on evidence.

## What it does

- **One command, any testing request.** `/qa-factory <request>` in Claude Code, `qa-factory: <request>` in Codex. A harness with no profile works too: one agent leads the stages.
- **Gets to know the project once.** Before the first request it reads the project, asks what it could not find, and keeps the answers with their source. Your answers reach every stage. Only a new answer of yours changes them.
- **Twenty-one pages of testing craft**: from requirements and test design to test code, manual passes, red analysis and reports. A stage reads the pages its work needs.
- **Checks its own result.** Checkers with a fresh context try to disprove the result before you see it.
- **Asks you only what it cannot find out**, and keeps your words.
- **Shows what changed.** At each stage's end it asks git which files changed outside the places you allowed and shows them as one question: keep them, or undo them yourself.
- **Runs stages by itself, if you let it.** With your grant it starts each stage as a separate agent (Claude Code). Without it, or when the test launch fails, the agent in the chat leads the same stages.
- **A cost page.** `factory dashboard page` writes a local page with requests, stages, time and cost.

## What it does not do

- It sends nothing outside your machine by its own step: no merge request, no tracker write.
- It does not guard writes. Your harness's own permission questions do: keep them on. The list of changed files shows only what git reports; `START.md` names what it cannot see.
- It masks secrets in its own records only. A secret typed into a command is not refused.
- It runs no fixed flows yet: every request goes as a free request.
- It is not meant for small projects and small requests. Checking an 18-line module took it 17 to 23 minutes and, by our estimate, 30 to 45 times the tokens' price of one agent with one prompt, which found the same three planted defects in half a minute. For a small question ask your agent directly.
- Codex: the agent in the chat leads the stages. Codex can run in the background, but starting stages that way is not measured yet, so the factory does not do it there.
- File names that are not UTF-8 are not shown in the list of changed files (Linux).

## Install

You need: git in the project (without it the list of changed files is not shown) and a coding agent. The package holds executables for Windows, Linux and macOS, amd64 and arm64; they are not signed, and only the Windows and Linux amd64 ones have been run by us. Nothing else is installed.

1. `git clone --branch v1.0.0 https://github.com/Xartaxana/AIQAFactory`. The factory is the folder `package/`; its program is `package/bin/<os>-<arch>/factory` (`factory.exe` on Windows), called `factory` below.
2. Compare the digest `factory install --digest` prints with `digest.txt` and with the one in the text of the release.
3. `factory install --project <your project> --trust-sha256 <digest>`
4. Follow `.light-factory/factory/START.md`: choose your harness's profile, answer the launch question once, place the command.

Everything the factory keeps is in `.light-factory/` of your project. To remove it, delete that folder, the command file and the line it added to `CLAUDE.md` or `AGENTS.md`.
