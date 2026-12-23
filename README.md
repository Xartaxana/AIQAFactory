# Light test factory 1.1.0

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
- **A cost page.** `factory dashboard page` writes a local page with requests, stages, time and cost.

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

1. In a folder your harness may read, for example next to the project: `git clone --branch v1.1.0 https://github.com/Xartaxana/AIQAFactory`. The factory is the folder `package/`; its program is `package/bin/<os>-<arch>/factory` (`factory.exe` on Windows), called `factory` below.
2. Compare the digest `factory install --digest` prints with `digest.txt` and with the one in the text of the release.
3. `factory install --project <your project> --trust-sha256 <digest>`
4. Follow `.light-factory/factory/START.md`: print the entry line and the command for your harness and place them. You may ask the agent in your chat to do steps 3 and 4; the digest you give yourself.

Everything the factory keeps is in `.light-factory/` of your project. To remove it, delete that folder, the command file and the line it added to `CLAUDE.md` or `AGENTS.md`.

# What changed in 1.1.0

One way of working in every harness (the program your agent runs in, such as Claude Code or Codex): the agent in your chat leads the stages of your request. Version 1.0.0 could also start the stages by itself; that is gone.

## What is simpler

- Nothing to choose, test or permit before the first request. Setup is one step after installing: `factory host_adapter register --print --profile <id>` prints the line and the command to place. `factory host_adapter list` names the profiles. A harness with no profile: leave `--profile` out.
- You may ask the agent in your chat to install and set up the factory. You still give the package digest yourself, from a place you trust.
- Unpack the release into a folder your harness may read, for example next to the project. Codex in its sandbox could not read a copy that lay in the system's temporary folder.
- Your harness may ask you to allow writing the entry line and the command file. Allow it: setup writes only these two.
- `FACTORY_HOST_PROFILE` is needed only when one harness runs inside another.

## What is better

- In Codex each stage now goes to a separate subagent, and the factory sees which files a request changed.
- A checker gets its pages one at a time, as before, but one subagent now goes on from page to page where the harness allows it. Until now every page started a new subagent, which read the same files again.
- The dashboard shows each stage's time in every harness, and the stage each model request belongs to.
- A question shows you only the question and the words to answer with; the factory's commands stay with the agent. The price of an answer is shown only where the answers differ in it.
- Permission to write tests in your repository is asked once, while the factory gets to know the project. Your `allow` then holds for later requests on every branch, and files inside that place are not in the list of changed files.
- A request may have more than one main target. Before, a plan that named two was sent back.
- The report of the work holds a file behind every action called done, a reason behind every action skipped and a file behind every defect; a report without them goes back to its stage once.
- Your answers reach the factory through a file, so no shell changes your words on the way.
- The dashboard prices Claude Opus 5.6 and Claude Sonnet 5.6. In Codex the price is still shown as unmeasured.

## What is gone

- The commands `factory free run`, `factory free wait`, `factory host_adapter probe` and `factory host_adapter grant`.
- The test launch and your permission to start separate agents.
- Stages no longer go on after you close the chat. A request waits until an agent leads it further.
- `factory free said` and `factory collect words` take their text from a file, `--file <file>`; standard input is no longer read.

## Before you update

- Let your open requests end, or stop them: `factory free resume --task <id> --choice stop`.
- A request whose stages version 1.0.0 was running by itself is not taken up by 1.1.0. You can still read it with `factory free status --task <id>`, and its files stay where they are. Stop it with the command above and start the request again. The cost of the one stage left running is missing from that request's total.
- A request that the agent in your chat was leading from its start goes on as before.
- Update when no stage is running. If the installer says "Access is denied", wait until no stage runs and repeat the same command with `--after-cut`.

## After you update

- If the project is in git, add the lines `/request.md` and `/reply.md` to `.light-factory/.gitignore`: these two files hold your words before the factory hides secrets in them. A new project gets the lines by itself.
- A project that version 1.0.0 already knows is not asked again from the start: the place for tests is asked when a request first needs it, and that answer holds for the branch you are on.
- Run `factory host_adapter register --print --profile <id>` again and replace the old entry line and command file with the new ones.
- The files `.light-factory/launch-grant.json` and `.light-factory/host-probe.json` and the folder `.light-factory/probe/` are no longer read. You may delete them.
