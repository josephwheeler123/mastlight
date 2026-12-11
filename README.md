# Mastlight

**Every session, one calm board.** Mastlight is an app for Mac and Windows for people who keep a lot of Claude Code sessions going at once, on one account or several. Every session tells you what it needs, and you answer it in one place. No more tab safari.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/changes-light.png">
    <img src="docs/img/changes-dark.png" alt="The Mastlight window: a session list on the left grouped by state, a session's Changes tab in the middle listing every file it changed, and the inbox on the right." width="900">
  </picture>
</p>

<p align="center"><a href="https://mastlight.io">mastlight.io</a> · <a href="https://mastlight.io/start">Getting started</a> · <a href="https://github.com/josephwheeler123/mastlight/releases/latest">Releases</a> · <a href="https://github.com/josephwheeler123/mastlight/discussions">Discussions</a></p>

Mastlight is in **early preview**. It is free, it has no account and no telemetry, and it is not signed yet (see Download).

## Download

Current version: **1.3.0**. New in 1.3.0: Mastlight also runs Codex CLI sessions on a Mac. Add a ChatGPT account, then start and resume Codex sessions with the same Conversation view, states and approval cards (Allow or Deny, in the app and on the phone). Codex asks once per account to trust Mastlight's hooks and once per folder to trust the folder, and Mastlight shows both as cards. A Codex session follows your permission setting. Codex is Mac only for now. New in 1.2.16: sessions and agents show the exact model and effort Claude used, never "Default" (agents a workflow starts included). Fixed in 1.2.16: a tab stays on its own conversation when a session runs Claude itself, and the session helper's log stays small. New in 1.2.14: long turns keep every message Claude writes, and the Conversation says how many earlier tool steps aren't shown. New in 1.2.13: security updates (Electron 44.10.0, and a patched Markdown renderer and sanitizer); nothing you see changes. New in 1.2.12: the session ⋯ menu opens under the header again, and has a one-click Restart and resume (same command, same conversation). Fixed in 1.2.11: you can see what you highlight again (selected text has its own clear color in the window and the terminal). Fixed in 1.2.10: NEW tags stay gone once you've seen them (a session no longer stays in Your turn with its NEW tags coming back). New in 1.2.9: a calmer main window (same words and controls, new look); Shift+Enter line breaks in your messages are kept; a line like "12. Test" keeps its number. Fixed in 1.2.8: a background command a session stopped itself no longer keeps the session showing as working. Fixed in 1.2.7: a stopped or aborted workflow no longer shows its agents as running. Fixed in 1.2.6: session cards no longer spill past the sidebar; the branch name shortens first and "+5 projects" becomes "+5 proj" when space is tight. New in 1.2.5: file names and links are no longer hidden in Conversation, and ⌘-click (Ctrl-click on Windows) opens web links and file paths in the terminal, as in iTerm. Fixed in 1.2.4: Conversation shows each reply once, and updates no longer ask to restart the session helper unless its code changed. New in 1.2.3: Conversation shows Claude's progress updates again as a quiet log beside the tool steps; only one-line "checking X" notes fold. New in 1.2.2: agent reports open from a one-line summary, and one shared list of secret shapes masks more key types in the MCP audit log. Fixed in 1.2.1: the Changes tab works on big repos; your queued messages show; NEW marks no longer pile up.

| | File | For | Size | SHA-256 |
|---|---|---|---|---|
| **Mac** | [Mastlight-arm64.dmg](https://github.com/josephwheeler123/mastlight/releases/latest/download/Mastlight-arm64.dmg) | Apple silicon (M1 or newer), macOS 13 (Ventura) or later | 148.4 MB | `22d0aa0e1124635081d4cc6595c55b41696f65c2c0d3492c8b5c988643013c8f` |
| **Windows** (new) | [Mastlight-Setup-x64.exe](https://github.com/josephwheeler123/mastlight/releases/latest/download/Mastlight-Setup-x64.exe) | Intel or AMD PCs, Windows 10 (1809) or 11 | 123.8 MB | `3bd3286b8681dc4b850ade096e9590858abb61feeb9f7df16c0415b6dcca47d8` |
| **Windows on Arm** (new) | [Mastlight-Setup-arm64.exe](https://github.com/josephwheeler123/mastlight/releases/latest/download/Mastlight-Setup-arm64.exe) | Arm PCs (Snapdragon, Surface Pro X), Windows 10 (1809) or 11 | 117.0 MB | `efe24fa3cbab90597fe96a4b249e71827fc4a80dad6b343682c3df1e4b5f6026` |

Every file is also on the [release page](https://github.com/josephwheeler123/mastlight/releases/latest). Check a download yourself if you like: `shasum -a 256 ~/Downloads/Mastlight-arm64.dmg` on a Mac, `Get-FileHash .\Mastlight-Setup-x64.exe` in PowerShell on Windows.

**The builds are not signed.** There is no Apple Developer ID or Windows code-signing certificate behind them yet.
- **Mac:** open the DMG, drag Mastlight onto Applications. On first open macOS refuses; choose Done, then go to System Settings, Privacy & Security, click **Open Anyway** next to Mastlight and confirm (macOS 15 and later no longer accept right-click and Open). If macOS says the app is "damaged" and offers no Open Anyway, run `xattr -dr com.apple.quarantine /Applications/Mastlight.app` once in Terminal.
- **Windows:** run the installer. SmartScreen says "Windows protected your PC": choose **More info**, then **Run anyway**. No administrator prompt.
- **Windows is new and untested on real PCs.** 1.1.2 was the first public Windows release; 1.3.0 is current. It was built and checked on a Mac, not run on a real Windows PC yet, so expect rough edges and please [tell us](#reporting-bugs) what you find.

Step by step, with pictures, on each system: **<https://mastlight.io/start>**.

## What it does

- **Claude and Codex sessions in one list** (Codex on a Mac), from one account or several. Group by state, by the repo each really works in, or by account, with each account's 5-hour and weekly limit in view.
- **One inbox.** Whatever is waiting on you lands there, oldest first, and you answer it right there.
- **Exact cards.** A permission request, plan or question shows the real command, plan or question with its options. Answer from the keyboard (from the message box, Option+1 allows once and Option+3 denies; Alt+1 and Alt+3 on Windows). There is no approve-everything button, on purpose.
- **Terminals that survive quitting.** Each session runs in a built-in terminal owned by a small background helper, so quitting or updating Mastlight leaves sessions running; open it again and every tab reattaches. After a crash or reboot it offers to restore them.
- **Your turn.** Finished sessions queue up oldest first, each with a reply box and your most-used quick replies.
- **Change Map.** A Changes tab shows every file each session changed after every turn, including edits made by Bash and subagents, flags the ones worth a look (deleted tests, lockfiles, migrations, secret-looking files), and works from copies, so it never writes to your repo. Step back through a file's history, comment on lines and send the comment to the session that made them.
- **Agent Board.** Every subagent a session launched, running or finished, with task, model, outcome and transcript, plus a strip showing a `GRAPH.md`'s progress.
- **Limits Pilot.** Each account's gauge forecasts when the limit will run out, warns at 80% and 95%, and shows when another account has more room. It never switches accounts for you.
- **Search every conversation.** Claude Code deletes its own transcripts after 30 days; Mastlight keeps its own copy (secrets redacted in the index) and searches all of it.
- **Actions and a git line.** Each session shows its branch, lines changed, uncommitted files and the PR with its checks. The Actions menu (commit, push, open a PR, review, fix review comments, resolve conflicts, recap) puts an editable prompt in Claude's box and waits for your Enter.
- **Usage at API prices.** What your tokens would have cost on the API, by day, model, project, account and session.
- **Split panes.** ⌘D / ⇧⌘D (Ctrl+Shift+D / Ctrl+Shift+H on Windows) add a shell beside a session, in its folder; the layout survives a restart.
- **Schedules.** Start a session with a prompt once, daily, on weekdays, every few hours or by cron, even with the window closed.
- **Sessions can run Mastlight.** An MCP server and a `mastlight` command (`--json`) let one Claude session list, read, message, answer, start and stop the others. Every call lands in an audit log in Settings. On by default; one switch turns it off.
- **No silent blocks.** A prompt left open in the terminal shows as a "Waiting on a prompt in the terminal" card, and your draft is kept until you answer.
- **And some calm.** A Firefly jar that shows every live session at a glance, a small arcade for the minutes while a turn runs, a daily tally, launch presets, replay export, and dev-container sessions.

<p align="center">
  <img src="docs/img/tour.gif" alt="A slideshow of four screenshots of Mastlight: the Changes tab, the Agents board, a limit warning, and conversation search." width="760">
</p>
<p align="center"><sub>A slideshow of the screenshots, not a recording. The sample sessions in them are made up.</sub></p>

| Agent Board | Changes |
|---|---|
| <picture><source media="(prefers-color-scheme: light)" srcset="docs/img/agent-board-light.png"><img src="docs/img/agent-board-dark.png" alt="The Agents board: a session's subagents with type, task, outcome and duration, finished ones folded under a heading" width="400"></picture> | <img src="docs/img/changes-light.png" alt="The Changes tab in light mode" width="400"> |

| Limits Pilot | Search |
|---|---|
| <img src="docs/img/limits-dark.png" alt="A banner warning an account is at 82% of its 5-hour limit" width="400"> | <img src="docs/img/search-dark.png" alt="Searching every conversation for a word, with matches highlighted" width="400"> |

## Requirements

- **Mac:** Apple silicon (M1 or newer), macOS 13 (Ventura) or later.
- **Windows:** an Intel, AMD or Arm PC with Windows 10 (version 1809) or 11. Git for Windows is recommended (Claude Code uses Git Bash when it is installed and PowerShell when it is not). Folders inside WSL are not supported yet.
- **Claude Code 2.1.85 or newer**, the first version where a hook can answer a question. Setup checks the version it finds.
- **For Codex sessions (optional, Mac only):** the Codex CLI (`npm i -g @openai/codex`) and a ChatGPT account. You add the account in Mastlight, which runs Codex's own `codex login` in a built-in terminal; Mastlight never sees the login. Trust Mastlight's hooks once from the card that appears.
- **A Claude subscription.** You sign in with your own; one account is plenty, more is fine. Each account has to be yours.

## Privacy

- No account, no telemetry, no server of ours. Everything runs on your computer.
- The one request the app makes by itself is a once-a-day check for a newer version. You can switch it off in Settings. Mastlight never downloads or installs an update by itself.
- Mastlight never sees, stores or types a Claude credential. Signing in is Claude's own `/login`, run in a terminal inside Mastlight. It reads only the email and plan of each account, never a token.
- Your own Claude settings files are never edited: the hook that shows cards is passed to each session on its command line.
- Claude Code itself talks to Anthropic as it always does.

## What is open and what is not

This repository holds **release downloads, this README and the issue tracker**. The **source code is not public**. Mastlight is proprietary — all rights reserved (see [LICENSE](LICENSE)); the installers are free to download and use, and no open-source license is granted; the third-party software the app bundles keeps its own licenses, which ship inside the app. If that matters for what you want to do, ask: hello@mastlight.io.

## Reporting bugs

- [Open an issue](https://github.com/josephwheeler123/mastlight/issues/new/choose). Say which version you have, whether you are on a Mac or Windows, and what happened. Issues are public, so leave out anything private (paths, project names, conversation text).
- Or email **hello@mastlight.io**.
- Questions, ideas and "here is how I use it" go in [Discussions](https://github.com/josephwheeler123/mastlight/discussions).
- Security problems: see [SECURITY.md](SECURITY.md).

## FAQ

The common questions (Is it made by Anthropic? Can I use more than one account? What does it send over the network? How do I remove it?) are answered at **<https://mastlight.io/#faq>**, and the first-open steps are at **<https://mastlight.io/start>**.

Mastlight is an independent app and is not affiliated with or endorsed by Anthropic. Claude and Claude Code are trademarks of Anthropic.
