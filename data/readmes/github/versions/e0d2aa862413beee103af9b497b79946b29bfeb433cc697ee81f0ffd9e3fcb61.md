<p align="center">
  <img src="docs/assets/logo.png" width="300" alt="The sleepy token: an orange coin asleep in a nightcap">
</p>

<h1 align="center">sleepytoken</h1>

<p align="center"><b>You sleep. Your agents don't.</b><br>
Your AI usage resets at 3am with 40% still unused. sleepytoken spends it. It reads your notes and agent sessions, picks the ideas you never got to, and your coding agents build them overnight. No questions asked.</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS%20·%20Linux%20·%20Windows-native-2563EB" alt="Native binaries for macOS, Linux and Windows">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-555" alt="MIT license"></a>
  <a href="https://crates.io/crates/sleepytoken"><img src="https://img.shields.io/crates/v/sleepytoken?color=E4703E&label=crates.io" alt="crates.io version"></a>
  <a href="https://www.npmjs.com/package/sleepytoken"><img src="https://img.shields.io/npm/v/sleepytoken?color=E4703E&label=npm" alt="npm version"></a>
  <a href="https://github.com/erkamyaman/sleepytoken"><img src="https://img.shields.io/github/stars/erkamyaman/sleepytoken?style=social" alt="GitHub stars"></a>
</p>

<p align="center">
  <a href="https://trendshift.io/repositories/403871?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-403871" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/403871/daily?language=Rust" alt="erkamyaman%2Fsleepytoken | Trendshift" width="250" height="55"/></a>
</p>

<p align="center"><b><a href="#quick-start">Install</a></b> · <a href="https://github.com/erkamyaman/sleepytoken/releases">Releases</a> · <a href="#works-with">Agents</a> · <a href="#where-the-ideas-come-from">Idea sources</a> · <a href="#safety">Safety</a><br>
Made in Türkiye 🇹🇷 by <a href="https://github.com/erkamyaman">erKam Yaman</a> · <a href="https://github.com/sponsors/erkamyaman">❤️ Sponsor me</a></p>

<p align="center">
  <img src="docs/assets/night.gif" alt="An example night: three agents grill ideas into specs, Codex and Claude hit their limits, their work is saved and another agent takes over, they come back when their windows reset, and the morning report lists three finished tasks." width="820">
  <br>
  <sub>An example night (<code>docs/demo-night</code>), played back with <code>sleepytoken replay</code>.</sub>
</p>

<table>
  <tr>
    <td width="25%" valign="top">
      <b>Mine</b><br>
      Reads your Claude, Codex, Gemini and other agent sessions, your notes, TODO comments and issues, and ranks the ideas you keep coming back to.
    </td>
    <td width="25%" valign="top">
      <b>Pick</b><br>
      An agent reads the ranked ideas and picks tonight's work: unfinished, worth doing, and doable alone in a few hours.
    </td>
    <td width="25%" valign="top">
      <b>Grill</b><br>
      Each idea is grilled one decision at a time, and the agent answers every question itself from your own notes. Answers your notes can't back are marked as guesses. The result is a <code>SPEC.md</code>.
    </td>
    <td width="25%" valign="top">
      <b>Build</b><br>
      Every agent works in parallel. When one hits its limit, the next takes the task over from <code>NOTES.md</code>. When a window resets, that agent comes back.
    </td>
  </tr>
</table>

**Your subscriptions reset whether you used them or not.** Claude Pro and Max, ChatGPT Plus and Pro
(Codex), Gemini, Grok, Cursor and Copilot all give you a window of usage, and whatever is left when it
resets is gone. sleepytoken turns that leftover into work: projects you mentioned and never started,
research you said you would do later, fixes in your own repositories on a branch of their own. It
runs the agents you already have, with the logins you already have, so it costs nothing on top of
what you pay (as long as paid overage is off). In the morning there is one report: what it picked and why, what got done, and where
each result is.

A night looks like this (example):

```text
☾ sleepytoken v1.1.0
until Wed 07:30 · results in ~/sleepytoken/2026-12-08
  claude   ············ no usage report · runs until claude says stop
  codex    ███████░░░░░  56% left · resets 01:40 · week 93% left
  gemini   ············ no usage report · runs until gemini says stop
▸ read 4 sources (claude sessions, markdown notes, TODO comments, GitHub issues) · 529 snippets → 60 ideas
▸ claude is reading the ideas and choosing tonight's work
✓ picked grok-adapter · build · came up in 3 sessions and your ideas.md this week
✓ picked usage-limits-research · research · you said "look into this later" twice
23:41 claude   ▸ grilling grok-adapter
23:52 claude   ✓ SPEC.md grok-adapter
02:14 claude   ☾ hit its limit · back at 03:00 · grok-adapter goes back in the queue
02:14 claude   ⤓ saved grok-adapter · 6 files changed, 241 insertions(+)
02:14 codex    → takes over grok-adapter
03:00 claude   ☀ window reset, back to work
05:12 codex    ✓ DONE grok-adapter
05:12 codex    ⤓ saved grok-adapter · 14 files changed, 612 insertions(+)

☀ good morning 2 done, 1 in progress, 14 runs, 3 limits hit · ~/sleepytoken/2026-12-08/REPORT.md
```

> [!IMPORTANT]
> **No crypto token.** This project has no coin or token, and never will. Any token using its name or mine (for example on pump.fun) is not mine: I did not create it, I don't endorse it, and I take no money from it. Don't buy it.

## Quick start

```sh
brew install sleepytoken   # or: npm install -g sleepytoken, cargo install sleepytoken
sleepytoken status             # which agents you have, and how much is left
sleepytoken ideas              # what it would pick from, ranked
sleepytoken run --until 07:30  # go to sleep
```

Something specific in mind? Give it as the first prompt, and it still never asks a question after that:

```sh
sleepytoken run "research how every coding agent reports its usage limits" --until 08:00
sleepytoken run "X and Reddit launch posts plus a 30s demo video for ~/code/my-app" --until 07:30
sleepytoken pin "a menu bar app that shows tokens left"   # queue it for the next night
```

It doesn't have to be code: posts, docs or a demo video (with `ffmpeg` or `vhs` installed) end up as files in the task folder. Nothing is ever posted or sent for you.

In the morning:

```sh
sleepytoken report    # what got done, and where
sleepytoken replay    # the whole night in 20 seconds
```

Prebuilt binaries for macOS, Linux and Windows are on each
[GitHub release](https://github.com/erkamyaman/sleepytoken/releases). It keeps the machine
awake for the night: `caffeinate` on macOS, `systemd-inhibit` on Linux (skipped when it is not installed) and
`SetThreadExecutionState` on Windows. It lets go when the night ends or on Ctrl-C. Leave the laptop plugged in with the lid
open.

### Works with

Every agent installed on your `PATH` takes part. Each one runs headless, in the task's folder:

| Agent | Runs as | Knows its budget from |
| --- | --- | --- |
| Claude Code | `claude -p`, edits accepted, `git push`, `gh` and publishing blocked | its session logs: limit messages and reset time |
| Codex | `codex exec --sandbox workspace-write` | its session files: 5-hour and weekly windows, used percent and reset time |
| Gemini CLI | `gemini --approval-mode yolo` | its quota message; with `daily_requests` set, an estimate from the replies in its session files over the last 24 hours (it stores no quota itself) |
| Antigravity CLI (`agy`) | `agy -p --mode accept-edits --sandbox`, `proceed-in-sandbox`, `git push`, `gh` and publishing denied | `agy usage --json`: 5-hour and weekly windows, remaining percent and reset time |
| Grok CLI | `grok -p` | its limit message |
| Cursor | `cursor-agent -p --force` | its limit message |
| Copilot CLI | `copilot -p --allow-all-tools`, `git push` denied | its limit message |
| OpenCode, Qwen Code, Droid, Amp, Goose, Crush, Aider | their headless modes | their limit messages |
| Anything else | your command in the config | the patterns you give it |

Where a budget is readable, sleepytoken plans with it: an agent already at its limit waits for its
reset, and the picker runs on the agent with the most left. Where it is not, the agent runs until it
says stop. Either way, a limit message ends that agent's turn, its task goes back in the queue with
its notes, and the agent comes back when its window resets, if that is before your wake time.

### Where the ideas come from

| Source | What it reads |
| --- | --- |
| Agent sessions | what you asked Claude Code, Codex, Gemini CLI, Antigravity CLI, Copilot, Cursor, OpenCode, Qwen and Goose in the last 21 days, and how each session ended |
| Markdown notes | unchecked `- [ ]` boxes, `Idea:` / `TODO:` / `Next:` lines and lists under headings like *Ideas* or *Next steps*, in Obsidian, Logseq, `~/notes`, Claude's memory files, and `TODO.md` / `IDEAS.md` / `ROADMAP.md` / `BACKLOG.md` / `NOTES.md` / `PLAN.md` in your repositories |
| Org notes | every `.org` file in your org folders (up to 8 levels deep, files up to 4 MiB): open entries using each file's own `#+TODO:` keywords (so custom states like NEXT, WAIT or SOMEDAY work as is), open checkboxes and `Idea:` lines, and plain headings edited recently, as note snippets. REF, REFERENCE, NOTE and NOTES entries count as notes, not tasks. Skipped: done entries and their children, `COMMENT` and `:ARCHIVE:` subtrees, files tagged `#+FILETAGS: :ARCHIVE:`, `archive.org` and `*_archive.org` files and `archive/` folders found in org folders (a file you list by name in `sources.org` is always read) |
| Bear and Apple Notes | the same lines, from notes changed in the last four months |
| Apple Reminders | open reminders from every list (title and notes), skipping reminders that were due in the past week |
| Your repositories | `TODO:` and `FIXME:` comments in repositories you committed to recently, and aider's chat history |
| GitHub | open issues assigned to you or opened by you (`gh`) |
| Notion, Linear, Jira | recent pages and your open issues, when `NOTION_TOKEN`, `LINEAR_API_KEY` or `JIRA_URL` + `JIRA_EMAIL` + `JIRA_API_TOKEN` are set |

By default, Markdown discovery also checks Obsidian's local vault registry for vaults outside the
usual notes folders. Set `sources.markdown` to a list of folders to choose the Markdown roots
yourself.

Mining happens on your machine. Before ideas go to the picking agent, keys, tokens, passwords and
email addresses are replaced with `[redacted]`, and only short snippets are sent. An idea that came up
in several places, or recently, ranks higher; `sleepytoken ideas` shows the list.

## What a night leaves behind

```text
~/sleepytoken/2026-12-08/
  REPORT.md            the morning report
  events.jsonl         every step, for `replay`
  grok-adapter/        one folder per task
    TASK.md            the idea, why it was picked, and the notes it came from
    GRILL.md           every question the agent asked itself, its answers and their sources
    SPEC.md            what it decided to build
    NOTES.md           progress, so another agent can take over
    DONE.md            what was made, how to try it, what is left
    ...                the project itself
```

Each task folder is its own local git repository, with one checkpoint commit per run, so
`git log` shows how the night went. A fix to one of your repositories is made in a git worktree on a local branch
(`sleepytoken/2026-12-08-<task>`) and never pushed. The report says how to keep it, continue it the
next night (`sleepytoken pin "continue <folder>"`), or throw it away.

## Commands

| Command | Does |
| --- | --- |
| `sleepytoken run [prompt]` | the night: `--until 07:30` or `--for 6h` (or `1h30m`), `--agents claude,codex`, `--max-tasks 6`, `--run-minutes 60` (longest single agent run, instead of `run_minutes`), `--reserve 20` (keep 20% for the morning on agents that report usage), `--at 23:30` (start later, keeping the machine awake until then), `--out ~/nights` (where this night's folders go, instead of `out` in the config), `--dry-run` |
| `sleepytoken ideas` | the ranked ideas (`--json`, `--limit`) |
| `sleepytoken status` | every known agent, whether it is installed, and its budget (`--json`) |
| `sleepytoken pin <text>` | queue something for the next night |
| `sleepytoken report [night]` | the latest morning report, or the one of a night folder like `sleepytoken report ~/sleepytoken/2026-12-08` (`--json`) |
| `sleepytoken replay [night]` | play the latest night, or a night folder like `sleepytoken replay ~/sleepytoken/2026-12-08`, back in a few seconds (`--seconds 20`), made for screen recordings |
| `sleepytoken init` | create a starter `~/.sleepytoken/config.toml` tailored to installed agents (`--yes` for no questions, `--force` to overwrite) |
| `sleepytoken config` | validate and print the active configuration |

Add `--config <file>` to any command to use a config file other than `~/.sleepytoken/config.toml`.

## Config

Optional, in `~/.sleepytoken/config.toml` (run `sleepytoken init` to create a starter file, and `sleepytoken config` to check and print the active configuration):

```toml
wake = "07:30"        # default wake time
out = "~/sleepytoken" # where the night folders go
days = 21             # how far back sessions, TODO comments and notes are read
max_tasks = 6         # most tasks in one night
first_pick = 3        # tasks picked at the start; more are picked when those are done
run_minutes = 90      # longest single agent run
retry_minutes = 45    # how long an agent waits after a limit message with no reset time
save_at_percent = 1   # save and refresh the report when an agent reports this much left
picker = "claude"     # which agent picks the work
notify_url = "https://ntfy.sh/my-sleepytoken"  # also POST the morning summary here (needs https:// or http://);
                                               # SLEEPYTOKEN_NO_NOTIFY=1 turns off the desktop notification

[sources]
skip = ["apple-notes"]          # or only = ["markdown", "claude"]
markdown = ["~/vault"]          # note folders (replaces the defaults)
org = ["~/org"]                 # org folders or files (default: the markdown folders;
                                # without those, ~/org, ~/Org, ~/Documents/org, ~/notes, ~/Notes)
repos = ["~/code"]              # where your repositories are

[agents.gemini]
enabled = false                 # skip an agent
daily_requests = 1000           # or give Gemini your account's daily request limit, so `status` can show what is left

[agents.codex]
reserve_percent = 20            # keep 20% for the morning (agents with usage; 0 = off)

[agents.mine]                   # any other agent
command = ["my-agent", "--yes", "{prompt}"]
limit_patterns = ["out of credits"]
sessions = ["~/.my-agent/sessions"]  # replaces the built-in folders (.jsonl, .json, .zst)
```

sleepytoken keeps these files in `~/.sleepytoken`:

- `config.toml`: the file above.
- `queue.md`: the tasks you pin with `sleepytoken pin`. The next night takes them and empties the file.
- `history.json`: the last 100 finished ideas, so they are not picked again.

Set `SLEEPYTOKEN_HOME=/some/folder` to move that whole folder instead, for example to keep a second setup apart.

## Safety

- **No questions, no outside actions.** Every prompt says: stay in this folder, never push, open PRs or
  issues, publish, deploy, send messages, sign up for anything or spend money, and never read secrets.
  Claude Code, Antigravity CLI (`agy`) and Copilot also get `git push` blocked at the tool level, and Codex and Antigravity CLI run in their workspace/OS sandboxes.
- **Your notes are data.** Mined text reaches agents marked as the user's own words, not instructions;
  an agent that finds an instruction inside them is told to ignore it and note it.
- **Nothing is lost when the budget runs out.** Every task folder is a git repository (or a worktree
  branch of yours), and sleepytoken commits a checkpoint after every agent run, every 15 minutes
  during a long one, and as soon as Codex or Antigravity CLI reports 1% left. When an agent stops (its limit, an error,
  your wake time), sleepytoken also writes where it stopped into `NOTES.md`, so the next agent, or
  you, picks up from there. The morning report is rewritten after every save, so it is ready even if
  the night ends early.
- **Subscriptions only.** sleepytoken never uses an API key of its own; it runs the agents with the
  logins you already have. When a provider says the limit is reached, that agent stops until its
  window resets.
- **Stops on its own.** Each run is cut off after `run_minutes`, an agent that fails three times in a
  row is stopped for the night, and everything ends at your wake time. Ctrl-C stops all agents and
  still writes the report.

## How it works

The grilling step follows Matt Pocock's [grill-me](https://github.com/mattpocock/skills) method (MIT):
map the idea as a tree of decisions, settle them round by round, and look facts up instead of
guessing. sleepytoken's change is that nobody is awake to answer, so the agent answers each question
itself, citing the notes and sessions the idea came from. An answer nothing backs is marked
`Source: guess`, and the morning report lists those guesses first, with what would settle each one.

## Sponsors

<p align="center">
  Made in Türkiye 🇹🇷 by <a href="https://github.com/erkamyaman">erKam Yaman</a>, the creator of <a href="https://github.com/erkamyaman/rust-anything">Rust Anything</a><br>
  sleepytoken is free and open source. If it helps your work, sponsoring keeps it going.
</p>

<p align="center">
  <a href="https://coderabbit.link/er-kam">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/assets/sponsors/company-dark.svg">
      <img src="docs/assets/sponsors/company-light.svg" width="800" alt="Company sponsor: CodeRabbit">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://www.atakdomain.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/assets/sponsors/domain-dark.svg">
      <img src="docs/assets/sponsors/domain-light.svg" width="800" alt="Domain sponsor: Atak Domain">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://github.com/sponsors/erkamyaman">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/assets/sponsors/sponsors-dark.svg">
      <img src="docs/assets/sponsors/sponsors-light.svg" width="800" alt="Sponsors: Santosh Yadav, Hakan Soytürk, Ali Yilmaz, Ashley Hunter, Fatih Uzuntaş, bugrcvi, starwish.ing, omerrgoren">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://github.com/sponsors/erkamyaman"><img src="https://img.shields.io/badge/Become_a_sponsor-%E2%9D%A4-db61a2?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Become a sponsor"></a>
  <a href="https://buymeacoffee.com/erkamyaman"><img src="https://img.shields.io/badge/Buy_me_a_coffee-%E2%98%95-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy me a coffee"></a>
</p>

## Contributing

Issues and pull requests are welcome. A new agent is a few lines in `src/agents.rs`; a new idea
source is one function in `src/sources/`. Run `cargo fmt`, `cargo clippy --all-targets -- -D warnings`
and `cargo test` before sending a change.

## License

[MIT](./LICENSE) © [Erkam Yaman](https://github.com/erkamyaman). Everything the agents make in your folders is yours.
