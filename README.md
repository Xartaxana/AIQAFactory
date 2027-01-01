# Light test factory 2.0.0

## What it is for

You give a testing or quality-engineering request in your own words: test this screen, write tests for this call, answer this question about the product. An agent with your project's tools could take that as one request and do it in one go. The light test factory is a program, `factory`, plus files it ships, that has the agent carry the request out in a set way instead. This is what the program adds:

- The work is split into steps. The program writes the instructions for each step into a file (a *brief*), and the agent you talk to hands that file to a new helper agent that starts with a fresh context (a *stage*).
- Between steps the program checks that the files a step left behind are complete and well formed (a *gate*). It does not judge whether what they say is right.
- Written guidance on testing technique, one page per topic, is copied into the request's folder, and steps receive pages from it (*craft pages*).
- What was asked, planned, done and checked is kept in files in your project (the *request record* and a *journal* of requests).
- Facts about your project, such as its commands and test stands, are kept and given to later steps (*project knowledge*). They are first collected once, before the first request (*onboarding*).
- At named points the request stops and waits for your answer.
- A request has a limit on time at work and on the number of steps (*ceilings*).
- A local page shows what requests used: model requests, tokens, list price, waits and warnings (the *dashboard*).

It is meant for fairly large projects. In our measured runs the tokens of a finished request cost several times those of one agent given the same request; on a project of 18 lines of code, about 30 to 40 times. For something small, ask your agent directly.

## How a request goes

You do not have to run commands yourself. The agent in your chat saves your words to a file, starts the request and then does what the program prints.

A request goes one of two ways. An ordinary one (a *free request*) is planned first; a *story* (a story, a task or a feature tested as a whole: requirements, check plan, testing, report) goes on a fixed route with no planner. You choose: the chat command `qa-story` (`--flow story` on the command line) starts a story, and any other request is an ordinary one, whatever it asks for.

For a free request the first step is a planner. It reads the request and picks one of three *routes* (how heavy the handling is) and says why:

- `answer`: the planner alone; its answer is written to `answer.md` in the request record.
- `work`: the planner, then one agent that does the work; its last message is the answer, which it also keeps in a file.
- `work_checked`: the planner, the agent that does the work, then up to two checking agents one after another, then a last agent that writes the final answer and saves what should outlive the request.

The limit of two checkers is the default in the shipped table `.light-factory/factory/data/free-stages.yaml`.

Onboarding is a request of its own, started with `--onboard`, with one step. An ordinary request is refused while the project has not been onboarded. If the knowledge file cannot be read, the start is not refused, and the steps are told that project knowledge is unavailable.

A gate that finds a problem sends the step back once. If the plan's form is still wrong after that, the request stops at a dead end (below); in the modes where nobody is asked, the request ends. Any other remaining problem is written down and the request goes on. A step that left no record file and was not sent back before is handed out once more; that does not count as its one return, so a gate may still send it back.

If your agent cannot start a helper agent, the program's text lets it do a step itself, and asks it to say in its answer that the stages were not independent. A later round of the same stage may go back to the same helper.

### Diagram: stages and routes

```mermaid
flowchart TD
    W["Your request in your words"] --> S["Start the request"]
    S -->|"onboarding, once"| O["Getting to know the project"]
    S -->|"ordinary request"| P["Planning"]
    P -->|"answer"| A["The answer, written by the planner"]
    P -->|"work"| X["Doing the work"]
    X --> R["The worker's last message is the answer"]
    P -->|"work_checked"| X2["Doing the work"]
    X2 --> C["Checking, up to two checkers in turn"]
    C --> F["The final answer"]
    O --> K["Project knowledge is saved"]
    S -->|"qa-story"| T1["Sources and understanding"]
    T1 -->|"you agree"| T2["The check plan"]
    T2 --> T2b["A second reader puts the plan right"]
    T2b -->|"you agree"| T3["Testing"]
    T3 --> T4["Two checkers, at most two returns to the tester"]
    T4 --> T5["The report"]
```

## What it consists of

- The program `factory`. It keeps the records, writes the briefs, runs the gates and prints what to do next. It starts no agent itself.
- Data tables shipped with it: the stages and ceilings, the texts of the briefs, the gate rules, the knowledge keys, the secret patterns, the dashboard settings and rates, the list of craft pages, and profiles for two agent hosts, Claude Code and Codex. The Claude Code profile carries its own form of the chat command; for Codex, and when no profile fits your session and you name none, the program prints a default form.
- The craft pages.
- `START.md`, the instructions for setting it up.
- Your chat agent and the helper agents. They are not part of the program; they do the reading, testing and writing.
- Your project: the factory's files live in the folder `.light-factory` inside it.

You call it from chat with a command, by default `qa-factory`. `factory host_adapter register --print` prints the text that sets this command up; you or your agent put it in place. The command name can be changed with `--name`. The package also ships `qa-story`, which starts a story, and `qa-collect`; `factory host_adapter register --print --command qa-collect` prints its text. Its text tells the agent to act only when you ask: first to ask you what went wrong and what the factory should do differently, unless your call already says it, and to record your reply, then to run `factory collect pack`. That command gathers records from `.light-factory/collect/` and, when it can count your free requests, figures about them (route, stage times, returns, and price where it was measured) into one new file under `.light-factory/collect/pack/`; the file can hold your own words. The page [docs/collect.md](package/docs/collect.md) says what the file holds and what is cleaned in it. `factory collect pack` sends nothing: you read the file and send it yourself if you wish.

Installing is a copy of a release package into the project, checked against a digest you approve: `factory install --project <folder> --trust-sha256 <approved digest>`.

### Diagram: parts of the product

```mermaid
flowchart LR
    U["You"] <--> M["The agent in your chat"]
    M -->|"runs commands"| P["The program factory"]
    D["Data tables and craft pages"] --> P
    P -->|"writes briefs"| M
    M -->|"hands a brief to"| H["Helper agents, fresh context"]
    H -->|"write their results"| L["Folder .light-factory in your project"]
    P <--> L
    H -->|"read, test and write as the request asks"| J["Your project and product"]
    L --> B["Dashboard page"]
    T["Session transcripts of the agent host"] --> B
```

## Where it stops and asks you

- **The two stops of a story.** After the sources, and after a second reader has gone over the check plan, you get a short digest of what the step recorded and the path of the whole list as a file, and agree with `go_on` or answer in your own words. See [the story](package/docs/story.md).
- **A question from a step.** Something only you can answer, and the step depends on it. You answer in your own words or with the offered word.
- **Permission to write.** A step asks to create and change files matching a pattern, such as test files. You choose `allow` or `deny`. An `allow` given during a request holds on the git branch where it was given, in later requests too; an `allow` given at the onboarding holds on every branch. To take it back, delete the matching lines of `.light-factory/opened.jsonl`.
- **A dead end.** A step cannot go on. You choose `retry` or `stop`, or say what to do differently.
- **A ceiling.** By default 20100 seconds of work or 110 steps handed out. You choose `go_on` or `stop`. You can set other numbers, for one request or for the project, with `factory free ceiling --set <name>=<n|default> [--task <id>]`.
- **Files changed outside the allowed places.** At the end of a request the program asks git which files changed since it began. It does not ask you about files in its own folder, in places where you allowed changes, or in places the plan names for the results (a file deleted there is still asked about). For the rest you choose `keep` or `undo`. Undoing is yours to do, and git is then asked again.
- **The questions left open.** When the work is finished you get the answer and, as one list, the questions the steps left open; in a story most of them come before the report, at the end of the check. The request stays open until you answer all or some of them, or close it with `stop`; what was done is kept.
- **Other unfinished requests.** A new start is held and lists them, so that you go on with one or add `--new`.
- **A request waiting for your answer** can also go on without it (`without`): what rests on the question is marked as not done.

The onboarding's instructions tell the agent to ask its numbered questions in one turn. The program takes at most one such ask in an onboarding request, and by default it refuses an ask that would bring the questions it counts under one onboarding version, permission questions included, above ten.

Questions are asked in the default mode, `live`. The environment variable `FACTORY_MODE` can set `comparison` or `night`, in which nobody is asked: a dead end stops the request, and in `night` a ceiling still waits for your word.

You can also act without being asked: `factory free status` shows where requests stand, `factory free resume --task <id> --choice stop` ends one, and `factory stop` stops the factory in this project until `factory stop --lift`. While stopped, only `version`, `install`, `stop`, `free status`, `journal tickets` and `record load` run.

### Diagram: where you stand

```mermaid
flowchart TD
    Y["You give the request"] --> RUN["Stages run"]
    RUN -->|"a question"| Q["You answer"]
    RUN -->|"permission to write"| AD["You allow or deny"]
    RUN -->|"dead end"| DE["You choose retry or stop"]
    RUN -->|"ceiling reached"| CE["You choose go_on or stop"]
    Q --> RUN
    AD --> RUN
    DE -->|"retry"| RUN
    DE -->|"stop"| FIN["The request ends"]
    CE -->|"go_on"| RUN
    CE -->|"stop"| FIN
    RUN -->|"files changed outside the allowed places"| CH["You choose keep or undo"]
    CH --> RUN
    RUN -->|"work finished, questions left open"| OQ["You get the answer and the list of open questions"]
    OQ -->|"you answer all or some"| RUN
    OQ -->|"stop"| FIN
    RUN -->|"work finished, nothing to ask"| END["You get the answer"]
    ST["You can stop the factory at any time"] -.->|"the next command is refused"| RUN
```

## What it stores in your project, and where

Paths are relative to the project root. Some files appear only once they are needed.

| Path | What is in it |
|---|---|
| `.light-factory/factory/` | the installed copy of the program and its files |
| `.light-factory/install.json` | the digest of the installed copy |
| `.light-factory/.gitignore` | written at a first install inside a git repository; it leaves out the installed copy, the receipt, the request and reply files and the stop flag |
| `.light-factory/free/<id>/` | one request: your words, the plan, the briefs, the work account, the checks, the last step's saved result, questions and replies, a copy of the craft pages and of project knowledge, the row log |
| `.light-factory/requests/journal.jsonl` | the journal of all requests and their tickets |
| `.light-factory/knowledge.yaml` | project knowledge, kept as a history of events |
| `.light-factory/ceilings.jsonl` | ceiling numbers you set for the project |
| `.light-factory/opened.jsonl` | the places you allowed or denied for writing |
| `.light-factory/reply.md` | your answer, on its way to the program |
| `.light-factory/stopped.json` | the stop flag |
| `.light-factory/collect/` | your words and notes about faults of the factory, and records the requests leave there; `pack/` holds the files that `factory collect pack` makes; `project.txt` holds a random code that stands for this project in those files; when the program writes a record there and finds no `.gitignore` in the folder, or an empty one, it writes one with the line `*`, and git then leaves out every file of the folder that it does not already track; a `.gitignore` with other text is kept as it is |
| `.light-factory/dashboard/` | the dashboard page `index.html`, its stored weeks and archive choices, build messages, and your optional `rates.yaml` |

What the request itself makes (a report, bug files, tests) goes where the request, you or the project say. In a story, a result with no such place goes to `results/` in the request record; in an ordinary request, evidence with no named place goes to `evidence/` there.

A *ticket* here is a name that groups requests. You can give it with `--ticket`; otherwise the program assigns one. No tracker is contacted.

## What it does not do and does not guard

- It installs no hook and does not intercept the agent's own tool calls. Nothing blocks a write or a shell command at the moment it happens; permission to write is something the agent is told, and changed files are looked for at the end of a request. That look needs git; without it, the request records that nothing was checked. The look does not see files that git ignores or files outside the repository.
- A stop does not interrupt an agent that is already working. Its next call of the program is refused. The program does not check who lifts a stop.
- The program makes no network call. This says nothing of what your agents reach with their own tools.
- The program starts no agent, runs no test and does not touch your product. It does not check whether the steps were really run by separate agents.
- The gates check form, not meaning: that files exist, are complete and point to things that exist.
- Some texts are checked against the shipped secret patterns, and against one pattern of your own if one is on record from your answer to a question and the knowledge file can be read. A request, a reply passed on with `--file` or a knowledge row that holds a match is refused. Text sent to `factory collect words` or `factory collect finding` is stored with each match, and each mail address the program recognises, masked, and is refused for a match only if one still stands after that. Your name and folder paths are not masked at that point; the pack replaces your user name and the project and home folder paths later, within the limits [docs/collect.md](package/docs/collect.md) names. Questions and answers are masked when the program prints them. Files are not cleaned: an answer that passes is stored as you gave it, in `questions/` of the request record and in the brief that passes it on, and so is whatever the agents write. A pattern-based check can only find what its patterns describe.
- The dashboard is no bill: it shows list price. A model with no rate shows `unmeasured`; a total with such a model in it shows the part that has a price, marked `incomplete`.
- A story sends nothing out on its own, only on your word, and after the check it has at most two returns to the tester.

## Commands

<!-- generated: commands -->
```text
usage: factory version
usage: factory install --digest | --project <folder> --trust-sha256 <approved digest> [--after-cut]
usage: factory host_adapter list | register --print [--profile <id>] [--name <name>] [--command <name>]
usage: factory knowledge add | list [--all] | set <key> | stale <id>, each with its --option value pairs
usage: factory journal tickets [--ticket <t>] | refile --request <id> (--to <ticket> | --about <words>) | remind --days <n or never>
usage: factory collect words --file <file> | collect finding [--kind <word>] [--task <id>] --file <file> | collect pack [--questions <word>]
usage: factory free start --request-file <file> [--ticket <n>] [--flow <word>] [--new] | free start --onboard [--request-file <file>] [--new] | free status [--task <id>] | free resume --task <id> --choice <retry|without|go_on|stop> [--file <their words file, with retry or go_on>] | free next --task <id> | free said --task <id> --question <n> (--file <file> | --option <allow|deny|keep|undo|go_on>) | free said --task <id> --checker <n> --page <p> --file <file> | free said --task <id> --page <p> --file <file> | free ask --task <id> --blocks <what rests on it> --file <question file> [--ban write --glob <test files below the project root>] | free ceiling --set <name>=<n|default> [--task <id>]
usage: factory record add --task <id> --file <rows> | record revise --task <id> --file <rows> | record stale --task <id> --id <a,b> --reason <words> | record load --task <id> [--section <a,b> | --id <a,b> | --trace | --chain | --open]
usage: factory dashboard page [--end] | dashboard archive <id>... | dashboard show <id>...
usage: factory stop [--lift]
```
<!-- /generated -->

The free request has its own page: [docs/free-request.md](package/docs/free-request.md), and the story: [docs/story.md](package/docs/story.md).

Installing and updating the program, and printing the text that sets up the chat command, are on the page [docs/install.md](package/docs/install.md).

Project knowledge and getting to know your project are on the page [docs/knowledge.md](package/docs/knowledge.md).

Craft pages, the written testing know-how shipped with the program, are on the page [docs/craft-pages.md](package/docs/craft-pages.md).

The request journal, the list of the requests started in your project with their tickets, is on the page [docs/journal.md](package/docs/journal.md).

The dashboard, a local page on what your requests did and what their tokens cost at list price, is on the page [docs/dashboard.md](package/docs/dashboard.md).

Notes about faults of the factory itself, and the pack you may send to its developers, are on the page [docs/collect.md](package/docs/collect.md).

The emergency stop and the check for secrets in text are on the page [docs/safety.md](package/docs/safety.md).

## Get it and install it

1. Get this version: `git clone --branch v2.0.0 https://github.com/Xartaxana/AIQAFactory`. The factory is the folder `package/` in it.
2. Find the program for your system: `package/bin/<os>-<arch>/factory` (`factory.exe` on Windows). This release holds darwin-amd64, darwin-arm64, linux-amd64, linux-arm64, windows-amd64, windows-arm64; `darwin` is macOS. The programs carry no publisher's signature. We have run the Windows and Linux ones for `amd64`; the others are built and not run by us.
3. Take the digest from the text of this release, https://github.com/Xartaxana/AIQAFactory/releases/tag/v2.0.0, and see that `digest.txt` holds the same one.
4. Install with that digest as the page [Install and setup](package/docs/install.md#installing-and-updating) says. It also tells how to update and how to remove the factory.
5. Go on with [START.md](package/START.md), which then also stands in your project as `.light-factory/factory/START.md`.

## What version 2.0.0 changes

The factory can now test a story as a whole: from its requirements, through a check plan you agree to, to tests, bugs and a report in which every requirement can be followed to its evidence, or to the reason why there is none. The ordinary request keeps its steps; what changed in it stands under "What is better".

## What is new

- **A story, started by its own command, `qa-story`.** Six steps with a fixed order: the sources and what they ask for, a check plan, a second reading of that plan, the testing, a check by a second tester and a critic, and the report. `qa-factory` still starts an ordinary request, whatever it asks for.
- **Two stops where you decide.** After the sources you see how the task was understood; after the plan you see what will be checked, how, and which new tests are proposed. You get a digest of about one screen, in your language, and the path of the full list. Say "go on", or say what to change: you are then shown what changed, and the work goes on. In a run told to ask nobody both are written down and passed.
- **Your words reach the work while it goes on.** A requirement or a correction you write in the chat during a step is passed to the step at work, where your agent's program can reach it, or else to the next one, if one is left, and later steps keep it.
- **Every requirement can be followed.** The record of a story ties each requirement to its checks, tests, results and evidence. `factory record load --task <id> --chain` prints the chain, and a requirement whose check is blocked is shown as blocked.
- **A test needs a reason.** The plan of a story says for each check whether it becomes an autotest, is walked by hand or is left to you, and why, unless it is simply walked by hand. The second reader joins tests that can be one; the critic sends back those that still can, and names what is missing.
- **A check that is checked.** In a story a second tester looks at the product again and a critic reads the tests and the conclusions. What they send back is repaired, and the critic reads that repair. If the critic sends something back once more, nobody reads the second repair, and the report says so.
- **A command to report on the factory itself, `qa-collect`.** It gathers what the factory recorded about its own work in your project into one file, with the secrets, mail addresses, your own user name and the paths of your home and project folders hidden where it recognises them. Names of other people and firms stay. It sends nothing: read the file, then send it if you wish.
- **Product pages.** What the program does and does not do, in nine pages: the free request, the story, installing, project knowledge, craft pages, the dashboard, the journal, safety, and collect.

## What is better, in an ordinary request too

- No step is told a time limit any more: a stated half an hour made testers stop early and leave parts of the product unchecked. A limit you set in the request reaches every step; the program does not enforce it.
- The report names what was checked and passed, with the file or test that shows it, and the main places that no test sees, with the reason.
- A bug names the step that breaks, or says it is not established, and has a picture where the fault shows on a screen.
- Tests follow your project's own means: its helpers, its test data, its way of waiting. Several values of one check are one test with parameters. The report says how many of the new green tests were seen to fail on a fault of the product or on a wrong answer put in its place, or that this is not known.
- What the person or the system refused is not done another way by a later step, until you allow it; it is written down as not done.
- You can end an unfinished request at any point, also while it waits for an answer, or when its plan or a question file cannot be read, and your last word on it holds. While the factory is stopped by `factory stop`, lift the stop first.
- A reply that holds a key or a token is refused before it is recorded, with the line to look at, as a request already was; the file it was written to keeps it until you delete it there. More forms of keys are recognised. In what is kept for the factory's developers, more forms of mail addresses are hidden.
- The dashboard says where a price is missing instead of leaving it out of the warnings.

## What a story costs

Measured against one agent given the same task in one prompt. On one Android application a story took 2.4 to 3.5 times as long and cost 3.9 to 4.9 times as much; on one web application it took 2.3 to 3.2 times as long and cost 8.3 to 9.5 times as much. An ordinary request took 1.2 to 1.3 times as long and cost 2.3 to 4.4 times as much. These figures come from builds made before this release; during part of the story runs on the web application other programs worked on the same computer, and how much time that added was not measured. Some steps were then still told half an hour; without it a request or a story may take longer and cost more. No run reported a false bug of its own; three bug files in each Android story rested on an answer given during the run and taken back later. These are two stories and one ordinary request on each application, with one model: a direction, not a proof. On the Android application the ordinary request found more bugs than the story; what the story adds there is the traced requirements, the plan you agreed to and the second check. For something small, use `qa-factory` or ask your agent directly.

## After you update

- Update when no step is running. On Windows the installer can end with exit code 1 and a line that begins `the new copy is installed; only the folder .light-factory/factory.incoming could not be removed`. The update is done. When no program of the old copy runs, repeat the same command with `--after-cut`; the next install is refused without it.
- Print the three commands again and put each entry line and command file in place, the new `qa-factory` ones instead of the old: `factory host_adapter register --print --profile <id> --command qa-factory`, then with `qa-story` and `qa-collect`. If you gave `qa-factory` another name, add `--name` with that name when you print `qa-factory`, and only then: two commands with one name would take the same file. If that name is `qa-story` or `qa-collect` itself, give the new command of that name another one with `--name`.
- A request in progress goes on with the new version. A step handed out before the update can be returned once for something only the new version asks for.
