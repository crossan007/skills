---
name: logseq
description: Write a thorough summary of this session's work, formatted as Logseq DB-graph outline blocks ready to paste into a journal page.
argument-hint: "[optional focus and/or diff level, e.g. 'only the login bug, full diffs']"
disable-model-invocation: true
allowed-tools:
  - Read(~/.claude/logseq-exports/**)
  - Edit(~/.claude/logseq-exports/**)
  - Write(~/.claude/logseq-exports/**)
  - Read(~/.claude/skills/wrapup/**)
  - Read(~/.claude/projects/**)
  - Bash(ls:*)
  - Bash(date:*)
  - Bash(xclip:*)
---

Write a thorough summary of what was done in this session that I can paste straight into my Logseq journal.

Scope: the whole session, unless I gave a focus here: $ARGUMENTS

## Steps

1. **Look for earlier exports from this session.** They are saved in `~/.claude/logseq-exports/${CLAUDE_SESSION_ID}/`, two files per export: `<time>.meta.md` and `<time>.md`. List that folder and read the newest pair. Older exports may be a single `<time>.md` with the metadata at the top. A missing folder means this is the first export.
2. **Ask, in a single AskUserQuestion call, whichever of these questions apply.** Skip any the focus above already answers.
	- *Coverage*, only if there is an earlier export. The options are "Only changes since the last export (recommended)" and "Everything in the session". Name the earlier export's time and summary line in the question.
	- *Edit detail*, as described under **How much of the file edits to show**.
3. **Write the summary**, following the rest of this file. Then check it:
	- every path in prose is absolute;
	- no block is nested more than 4 levels deep;
	- every `diff` block is a real diff, with no notes written inside it;
	- if it runs past about 300 lines, look for left-out kinds of commands and edit scripts that slipped in.
4. **Save the export and its marker** in `~/.claude/logseq-exports/${CLAUDE_SESSION_ID}/`, named with the local time from `date +%FT%H-%M-%S`:
	- `<time>.md`: the export text and nothing else. No surrounding fence, no metadata. Its first line is the first block (`- … [[claude-export]]`), and it keeps the tabs.
	- `<time>.meta.md`, with these lines:
		- the time
		- the focus
		- the coverage and edit detail chosen
		- a `Covered up to:` line naming the last request or action included, specific enough to find that point in the conversation again after it has been summarised
5. **Copy it to the clipboard and report**, as described under **Output**.

If `${CLAUDE_SESSION_ID}` above was not replaced with an ID, treat earlier `/logseq` outputs visible in this conversation as the markers. Still save the export, under `~/.claude/logseq-exports/unknown-session/`, so it can be copied.

### Only changes since the last export

- Include what happened after the `Covered up to:` point.
- From the earlier export, include only what has changed since: an open item that got done or dropped, a finding that turned out wrong, a change that was undone. Say what it was before and what it is now. Don't repeat anything that hasn't changed.
- End the first block's summary with "(continued from the <time> export)", before ` [[claude-export]]`.
- **Files** lists only files touched since the last export.

## How much of the file edits to show

If files were created or changed in scope, ask me how much of those edits to include (step 2). The options:
- **Summary (recommended):** one line per file saying what changed and why. No code.
- **Small edits as code:** the changed lines for edits of 10 lines or fewer, as a fenced `diff` block; larger edits summarised.
- **Full diffs:** a fenced `diff` block for every edit, however long.
- **Files only:** just the path and "modified" in **Files**.

Edits that are committed **and** pushed to a remote are never shown as code, whatever level is chosen. Give the commit reference instead: repo path, short hash, subject line, branch and remote, plus a link to the commit if the remote has a web URL. Check with read-only git commands, e.g. `git -C <repo> branch -r --contains <hash>`. Edits that are uncommitted, or committed but not pushed, follow the chosen level. Say which state each one is in.

Skip the question if no files were created or changed, or if every change is already committed and pushed. Whatever level is chosen, the commands kept under **Commands and code** are copied in full.

## Content

Base it on what actually happened (commands run, tool output, files changed), not on what was planned or discussed. Be clear about the status of each thing: done and verified, done but not verified, tried and failed, or still open.

Use these sections, in this order, as the heading blocks under the first block. Leave out any section with nothing in it.
- **Goal / context**: what I was trying to do and why, in a line or two.
- **What was done**: the concrete steps, with versions, commit hashes and settings that matter. Enough detail that I could repeat or undo it months from now without this conversation.
- **Findings**: root causes, measurements, surprising behaviour, dead ends worth remembering (and why they were dead ends).
- **Decisions**: what was chosen and the reason, including options deliberately rejected.
- **Changes left in place**: what is different now on each machine/device/repo, and how to undo each one.
- **Files**: every file interacted with, local or remote, with what happened to it (read, created, modified, deleted, installed, pulled, pushed). Leave out files that were only read as background context and are incidental to the session's purpose, such as CLAUDE.md, memory files or a doc skimmed for orientation. A file the session was about, such as one it created, changed or debugged, is always listed, even if a given step only read it. One line per file. Group them:
	- **By root.** When two or more files share a repository, the parent block is the repository's absolute path (`` - `/home/user/src/example-app` ``), and the files under it use paths relative to it (`app/src/main/…/Album.kt`), as git shows them. Files outside a repository that share a folder are grouped the same way under the deepest folder they share. A file with no sibling keeps its absolute path on its own line.
	- **Then by commit**, inside a repository, where the files belong to one: `` - Commit `abc1234` (not pushed) ``, then its files. Leave out temporary files in scratch folders (`/tmp`, the session scratchpad) unless something still depends on them. Don't repeat what **Changes left in place** already says about a file.
- **Open items**: what is still to be done, decided, checked or undone, within the scope and coverage of this export. Read `~/.claude/skills/wrapup/SKILL.md` and use its **What counts** section, including the part about summarised sessions, and the "Is it still open?" check under **Checking**. Use nothing else from that file: no tracker lookups, groups, numbering or filing. If coverage of the early session is partial, say so in a block under this heading. If the file is missing, list follow-ups, untested or uncommitted changes, temporary things to undo, jobs still running, and unanswered questions.

Skip routine chatter. Prefer specifics over adjectives.

### Commands and code

Include a command, under the step it belongs to, when it carries knowledge I'd otherwise have to look up or reconstruct to do this again. The test: *could I retype it from memory, or would I need to look up its tool, flags, syntax, filter or endpoint?* This applies to commands that were run and to commands I was given to run. When unsure, include it.

Include:
- Commands that changed something: build, install, commit, rebase, push, copy, delete, a setting written, an API request that creates or changes data.
- Diagnostic and inspection commands that query a system, device, service or API in a way that isn't obvious, read-only or not. For example:
	- `adb shell "dumpsys power | grep mWakefulness="`
	- `apksigner verify --print-certs …`
	- `nvidia-smi --query-gpu=… --format=csv`
	- `curl … /api/albums?assetId=…`
	- `gh pr list --json … -q …`
	- `ffmpeg … -vf "fps=10,scale=320:180,tile=4x3"`
- A command whose output is the evidence for a finding. Put it next to that finding.
- The final run of a test or build whose result is reported.

Leave out these, and say in prose what was done, with paths where they matter ("read the overlay plugin, `/home/…/OverlayViewPlugin.kt`"):
- Navigation and listing: `cd`, `ls`, `pwd`, `find` used to get oriented.
- Reading files or source code: `cat`, `head`, `tail`, `sed -n`, `grep` through a codebase.
- Routine repo checks: `git status`, `log`, `show`, `diff`, `branch`.

Commands and scripts that write files (Python `write_text`, `cat > file <<EOF`, `sed -i`, `tee`, the Edit/Write tools) are file edits, not commands. Show them at the edit-detail level chosen (see **How much of the file edits to show**), never as the script itself.

For the commands that are kept:
- Copy them verbatim: same flags, quoting, paths and order. Don't paraphrase, shorten or "tidy" them. The one exception is secret values, which are replaced as described under **Secrets** below.
- If a one-liner chains a kept command with left-out parts (`cd … && cat …; adb shell "dumpsys …"`), you may quote only the kept part, copied verbatim. Mark it by ending the parent block's text with "(excerpt)", never as a block of its own.
- If the same command was run many times with only trivial differences, give it once and say how often and what varied.
- A failed attempt gets one line of prose with the error. Include the failing command itself only when the failure is worth knowing, such as a task name or flag that doesn't exist. A loop of fail, fix, retry collapses into the final run plus a short list of what failed and how it was fixed.
- For a commit, give the commit reference (see **How much of the file edits to show**), not the commit command and its message.

### Paths

Always give the full, direct path of every file mentioned, never just a file name.
- Local files: absolute paths with `~` expanded (`/home/...`, not `~/foo`, `./foo` or `foo.txt`). This applies to prose; inside copied commands, keep the path exactly as it was typed. The one other exception is the grouped list in **Files**, where a file's path is relative to its parent block's absolute path.
- Files on another machine or device: prefix the host, e.g. `my-device:/system/framework/services.jar`. For web resources, the full URL.

### Secrets

Never include a secret (API key, password, token, private key, session cookie). Inside a copied command or piece of code, this is the only change allowed: replace just the secret value with a placeholder naming where it is stored, and copy the rest verbatim as usual:
`API_TOKEN=<redacted: /home/user/.config/example-app/token>`

## Logseq format (DB graph, not the file-based/Markdown version)

This is pasted into a Logseq **DB graph**, where several old Markdown conventions don't apply.

### Blocks and headings
- Every block starts with `- `. Nest with one tab per level, about 4 levels deep at most. Lines inside a fenced code block are part of their block (see **Code**).
- The **first block** is a one-line, plain-text summary of the session that reads well when collapsed, ending with ` [[claude-export]]`. It is never a heading. Everything else is nested under it.
- The section blocks under it are headings: `#`, `##` or `###`, then a **space**, then the text, at the start of the block (`- ## Findings`). The space is what makes it a heading rather than a page reference.
- No tables, horizontal rules or `>` quotes.

### References, not tags
- Pasting into this graph never creates a real tag. Tested 2026-12-17: `#claude-export`, `#[[claude-export]]` and `#Task` all became plain `[[page]]` references. So write references, and no tags at all.
	- This is a workaround. I want real tags (`#claude-export` on the first block, `#Task` on open items) once Logseq parses tags out of pasted multi-line text. When editing this skill, or if I mention a Logseq update, suggest re-running the test: paste `- tag test A #claude-export` and `- tag test C #Task` into a scratch page and see whether they come out as tags.
- Every export is marked with exactly one reference, ` [[claude-export]]`, at the end of the first block. It is how I find all exports, from that page's linked references.
- Outside code, a `#` immediately followed by text with **no space** (`#example`, `#12`) turns into a page reference when pasted. Write an issue or PR number another way ("issue 12") or put it inside backticks. Text inside inline backticks and fenced code blocks is left alone, so leave copied commands and code as they are.
- Refer to projects, devices, apps and services with `[[Page]]` references, sparingly: only things I'd want a page for, not every noun.

### Open items
- Open items are plain blocks under the **Open items** heading, one per item, phrased as an action: `- Test Chromecast after the debloat`.
- No `#Task`, and no `TODO`, `LATER`, `NOW` or `DONE` keywords: pasting doesn't make any of them a task. I'll turn the ones I want into tasks myself.

### Dates
- Use absolute dates and times (2026-12-16 14:33), never "today" or "earlier". If times come from clocks in different time zones, give the zone.
- Link a date to its journal page when I'd want to jump to what I did that day: an earlier change being undone or built on, an earlier session's finding, when something was first set up. Journal pages are titled `yyyy-MM-dd EEE`, so write the link as `[[2026-12-16 Wed]]`. Get the weekday right: if unsure, check it with `date -d 2026-12-16 +'%F %a'`.
- Don't link the date(s) of this session itself, since the summary will sit on that journal page. Don't link timestamps that only place an event in a log or in this session (11:06:39 crash, log covers 10:26–10:50); write those as plain text.

### Code
- Each command or code snippet goes in its own child block holding only a fenced code block with a language (`bash`, `kotlin`). The fence lines and the code are indented to the block's content: the block's tabs plus two spaces.
	````
	- Built the release APK
		- ```bash
		  cd /home/user/src/example-app && ./gradlew assembleRelease
		  ```
	````
- Short identifiers in prose (package names, settings, versions, paths) use inline backticks.

### Not supported in DB graphs
- No `key:: value` properties.
- No `SCHEDULED:` or `DEADLINE:` lines.
- No `[#A]` priorities. Put dates and priorities in the text.
- No `((block refs))`.

## Output

Don't paste the export into the chat. Copying it from there brings the surrounding code fence along, and Logseq then breaks the outline at the first inner code block. Instead:

1. Copy the saved file to the clipboard: `xclip -selection clipboard ~/.claude/logseq-exports/<session>/<time>.md`.
2. Reply with three short lines and nothing else: that it's on the clipboard, how many lines it is, and the file's full path.

If `xclip` fails, for example because there is no display, say so in one line, give the file's path, and show the export in one fenced code block using four backticks (````). Say that the first and last lines, the fences, must not be pasted.

Don't change any file other than the two in step 4.
