# Claude Code skills

My personal collection of skills for [Claude Code](https://code.claude.com/docs). Each one is a folder with a `SKILL.md`: plain instructions that teach Claude how to do a particular task the way I like it done. I add to it as I find things worth reusing.

## Skills

| Skill | What it does | Needs |
| --- | --- | --- |
| [`logseq`](logseq/SKILL.md) | Summarizes a session as an outline, ready to paste into a Logseq journal page | The `wrapup` skill, a Logseq DB graph, and `xclip` for copying to the clipboard |
| [`wrapup`](wrapup/SKILL.md) | Lists a session's open items, shows which would be lost if you closed it, and offers to file them | Optional: `gh` or an MCP connector, to check and file tickets |

## Install

Clone the repo, then copy the skills you want into `~/.claude/skills/`:

```bash
git clone https://github.com/crossan007/skills.git crossan007-skills
mkdir -p ~/.claude/skills
cp -r crossan007-skills/wrapup ~/.claude/skills/
```

To make a skill available in a single project only, copy it into that project's `.claude/skills/` instead. Skills that refer to other files by path may need those paths updated.

## Use

Type a skill's name as a slash command in Claude Code, followed by any arguments it takes:

```text
/wrapup only the login bug
```

Claude can also start a skill by itself when it fits the task, unless its `SKILL.md` sets `disable-model-invocation: true`.

## Make them your own

These are written for my setup, so expect some personal preferences in paths, formats and tools. Read a skill's `SKILL.md` before installing it, including the `allowed-tools` list, which names the tools it can use without asking you first. To adapt one, just edit the text.
