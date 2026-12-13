# Setting it up

## 1. Copy the template
The repo already holds every folder and template file.

- **Shared drive (Google Drive, SharePoint):** click **Code > Download ZIP**, unzip it, and upload everything except `about-this-template/`, `README.md`, `index.html` and `demo.gif`. Those explain the template and stay on GitHub. Uploading folders keeps everything inside them, so the structure arrives as it is.
- **Git (for agent tools like Claude Code, Codex or Gemini CLI):** click **Use this template** to create your own copy on GitHub, then clone it.

## 2. Fill in the context files
Start with these, in order. Each takes 15 to 30 minutes:
1. `about-the-team.md`
2. `company.md`
3. `brand-voice-and-editorial.md`
4. `audience-and-positioning.md`
5. `proof-points.md`

Then the rest. Leave `memory.md`, `learning.md` and `wiki.md` empty: sessions and the weekly task fill them as you work. Copy `00 Hub/Templates/status.md` into each live campaign folder.

A fast way to draft them: give your AI assistant your website, a recent deck and your CRM, and ask it to draft each file using the headings in the template. Then edit. Claude drafts; a person decides.

## 3. Connect the folder to your AI tools
The files are plain Markdown, so any assistant that can read files can use them. How you connect depends on the tool:

| Tool type | Examples | How it finds the instructions | Can it log and run upkeep? |
|---|---|---|---|
| Agent tools that work in a folder | Claude Code, Codex, Gemini CLI, Cursor | Loads `AGENTS.md`, `CLAUDE.md` or `GEMINI.md` at the root automatically | Yes, if it can write to the folder |
| Chat apps with projects | Claude, ChatGPT, Gemini | The line in step 4, added to the project or custom instructions | Only if it can write to the drive; check your tool |
| Chat apps without folder access | Any assistant with file upload | The line in step 4, plus the files uploaded to the project | No: upkeep runs elsewhere |

- Where a tool can connect a drive folder, connect the **whole** folder, not subfolders. Every path in AGENTS.md starts from the root.
- Where a tool only takes uploads, upload the always-read files and the ones you use most, and upload them again when they change.
- If the team uses several tools, pick one that can write files and run scheduled tasks to own the upkeep in step 6.

## 4. Point your assistant at AGENTS.md
Add this to your project or custom instructions:

```
Before every task, read 00 Hub/AI/AGENTS.md and follow it.
```

Agent tools read the root files instead:
- `AGENTS.md`: the open, shared name, read by many agent tools
- `CLAUDE.md`: imports AGENTS.md, for Claude Code
- `GEMINI.md`: points to AGENTS.md, for Gemini CLI

All three lead to the same rules, so you only ever edit `00 Hub/AI/AGENTS.md`.

## 5. Add the skills
The folders in `00 Hub/AI/skills/` hold the procedures: drive-filing, linkedin-post, blog-brief, publish-check and memory-upkeep. Edit the placeholders in each first.

- If your tool supports skills (Claude does), upload each folder as a skill.
- If it doesn't, leave them as files. AGENTS.md already tells the assistant to read the matching SKILL.md when a task calls for it.

## 6. Schedule the upkeep
In the tool that owns the upkeep, create three scheduled tasks:

| When | Prompt |
|---|---|
| Weekly, Monday morning | `Run the memory-upkeep skill's weekly rebuild. Post the summary to [channel].` |
| Weekly, Friday | `Run the drive-filing skill's weekly audit. Post the flags to [channel]. Move nothing without approval.` |
| Monthly, first Monday | `Run the memory-upkeep skill's monthly tidy-up. Post proposals to [channel] for approval.` |

Name one owner who answers the "needs a decision" flags.

## 7. Tell the team
Share the folder map and naming rule once, in your team wiki. The audit keeps it honest after that.
