# Marketing AI Workspace

A folder structure and set of context files that give any AI assistant the same team, company, product, brand and audience context for every marketing task. Works with Claude, ChatGPT, Gemini or any assistant that reads files. Fill in the templates, connect the folder.

**[See how it works](https://rubywwww.github.io/marketing-ai-workspace/)**: pick a task and see which files the assistant reads and where the output is saved.

![Demo walkthrough](demo.gif)

## The problem

Everyone in the marketing team used AI for content, campaigns and reporting, but each person worked in their own workspace with their own context. One marketer's brand rules were last quarter's. Another's had the old product names. Nobody's matched, and nobody knew which version was current, so the same post, email or campaign brief came out differently depending on who asked.

The fix was one shared drive that holds the context for everyone: instructions, team and brand files, memory and a wiki. It also needed a routine for keeping them up to date, so the context stays current instead of quietly going stale.

## What I built

One shared drive that works for people and for any AI assistant:

- **One entry point.** Every session starts by reading one `AGENTS.md`, the open, shared name for agent instructions.
- **A small always-read set**, about 3,000 tokens that don't grow. Everything else loads only when a task needs it.
- **Context split by job.** Team, company, product, brand, audience and proof points each have their own file, so a task reads only what it needs.
- **Every fact in one place.** Numbers live only in proof points, priorities only in campaign context. Nothing goes out of sync.
- **Memory that lives with the work.** Each campaign keeps its own `status.md`. A short shared index says what's live.
- **Context that updates itself.** Sessions log decisions as they happen. Scheduled tasks rebuild the index weekly and tidy up monthly.
- **A filing rule and a weekly audit**, so the drive stays clean.

```mermaid
flowchart LR
    S[Session starts] --> C[AGENTS.md]
    C --> A[Always read<br/>about the team<br/>anti-AI style<br/>memory index]
    C --> T[Read by task<br/>project status.md, company,<br/>product, brand voice, audience,<br/>proof points, learning, wiki...]
    C --> K[Skills on demand<br/>LinkedIn post, blog brief,<br/>publish check, filing]
    A --> W[Do the work]
    T --> W
    K --> W
    W --> F[Save in the right folder]
    W --> L[Log one dated line<br/>as soon as something<br/>is decided]
    L --> R[Weekly scheduled task<br/>rebuilds the memory index,<br/>flags gaps and conflicts]
    R -.next session.-> S
```

## The structure

```
AGENTS.md                      points to the real instructions
CLAUDE.md                      imports AGENTS.md, for Claude Code
GEMINI.md                      points to AGENTS.md, for Gemini CLI
00 Hub/
  AI/
    AGENTS.md                  the one entry point
    ABOUT ME/
      about-the-team.md        always read
      anti-ai-writing-style.md always read
      memory.md                always read: 40-line index, rebuilt weekly
      brand-voice-and-editorial.md   read for any writing
      learning.md                    read for any writing, append only
      audience-and-positioning.md    read for planning, messaging, competitors
      company.md                     read for PR, awards, bios
      product-and-technology.md      read for product and sales
      proof-points.md                read for awards, web pages, sales assets
      campaign-context.md            read for planning and priorities
      visual-identity.md             read for design
      wiki.md                        read for CRM and tool setup, append only
    skills/
      drive-filing/            where files go, what they're called
      linkedin-post/           post structure and output format
      blog-brief/              what to deliver for a blog
      publish-check/           compliance questions and sign-off
      memory-upkeep/           weekly rebuild, monthly tidy-up
  Templates/                   structures to reuse, incl. status.md
01 Brand/
02 Product and Sales/
03 Content/
04 Campaigns/
  2027/
    2027 Q1 Feb Webinar - Example Topic/
      status.md                the campaign's own memory
05 PR and Awards/
06 Ops and Data/
99 Archive/                    nothing is deleted, it moves here
```

This is what goes in your drive. The repo also holds `about-this-template/` (the [setup guide](about-this-template/setup.md) and [design principles](about-this-template/principles.md)), plus this README and the demo. Those stay on GitHub.

Every file under `ABOUT ME` and `skills` is a template: headings, guidance in comments and placeholders to fill in. `anti-ai-writing-style.md` is ready to use as it is.

## The essential files

| File | What it holds | Read when | Updated by |
|---|---|---|---|
| `AGENTS.md` | What to read when, logging rules, folders, naming | Every session, first | A person, rarely |
| `about-the-team.md` | Who the team is, who owns what, how to respond | Every session | A person, rarely |
| `anti-ai-writing-style.md` | Banned words and patterns | Every session | A person, rarely |
| `memory.md` | Index of live projects, recent decisions, open conflicts | Every session | Weekly scheduled task only |
| `status.md` (per project) | Dated log of decisions and next steps | Any task for that campaign or project: copy, assets, reports, planning updates | Sessions, as decisions happen |
| `brand-voice-and-editorial.md` | Spelling, voice, tone, channel notes | Any writing: social posts, emails, newsletters, blogs, web copy, ad copy, award entries | A person, yearly |
| `learning.md` | Team patterns learned from corrections | Any writing task (same tasks as brand voice) | Sessions append; monthly tidy-up promotes |
| `audience-and-positioning.md` | ICPs, buying group, customer language, competitors, objections | Campaign planning, targeting and segments, messaging, persona-based copy, competitor research, battlecards | A person, quarterly |
| `company.md` | Approved descriptions, mission, story, leadership, milestones | Award submissions, PR and press releases, about pages, speaker bios, company boilerplate, partner or investor materials | A person, rarely |
| `product-and-technology.md` | Each product, how it works, limits, glossary | Product explainers, website product pages, sales enablement (decks, one-pagers, demos), battlecards, technical blogs, FAQs | A person, when products change |
| `proof-points.md` | Evidence behind claims: benchmarks, customer results and quotes, awards, press, certifications, partners, own research. Each with a source and public/internal status | Award submissions, website pages, sales enablement (decks, one-pagers, battlecards), case studies, PR, campaign copy, anything stating a result, number or customer | A person, monthly |
| `campaign-context.md` | This quarter's priorities, goals and campaigns | Campaign planning, content calendars, quarterly priorities, deciding what to work on next, reporting against goals | A person, monthly |
| `visual-identity.md` | Colours, type, logo rules, imagery | Graphics, slides, social images, landing page design, design briefs | A person, yearly |
| `wiki.md` | IDs, integrations, specs | CRM workflows, integrations, tool setup, building reports, anything needing an ID or spec | Sessions append; monthly tidy-up |

## Works with any AI tool

Every file is plain Markdown. The rules live in one `AGENTS.md`, and small `CLAUDE.md` and `GEMINI.md` files at the root point to it, so agent tools load the same rules automatically. Chat apps like ChatGPT, Gemini and Claude get one line in their project instructions. The shared context works in all of them. Logging and the scheduled upkeep need a tool that can write files, so one tool owns the upkeep for the whole team. Details in [about-this-template/setup.md](about-this-template/setup.md).

## How it stays current

- **During work:** when something is decided, the assistant adds one dated line to that project's `status.md` straight away. It doesn't wait for the session to end, because sessions often stop without one.
- **Weekly:** a scheduled task rebuilds `memory.md` from every `status.md`. It flags folders that changed with nothing logged, and entries that contradict each other.
- **Monthly:** a scheduled task promotes confirmed learnings into the core files, archives replaced facts and flags inactive projects.
- **Quarterly:** the owner reviews `campaign-context.md`, `audience-and-positioning.md` and `product-and-technology.md`.

Only the weekly task writes the shared index. Sessions only append to project files, so two people working at once can't overwrite each other. Conflicts go to a named owner, never resolved by guesswork.

## Use it

1. Download the ZIP (**Code > Download ZIP**), unzip it and upload everything except `about-this-template/`, `README.md`, `index.html` and `demo.gif` to your shared drive. Those explain the template and stay on GitHub. All the folders and template files come with it, so there's nothing to recreate. If your team works in Git instead, click **Use this template** to get your own copy on GitHub.
2. Fill in `about-the-team.md`, `company.md`, `brand-voice-and-editorial.md`, `audience-and-positioning.md` and `proof-points.md` first.
3. Connect the **whole** folder to your AI tools (or upload the files, where a tool only takes uploads).
4. Add one line to your project instructions: `Before every task, read 00 Hub/AI/AGENTS.md and follow it.` Agent tools pick up the root files automatically.
5. Install the procedures as skills where your tool supports them, and set up three scheduled tasks in one tool that can write files: weekly rebuild, weekly filing audit, monthly tidy-up.

Full steps are in [about-this-template/setup.md](about-this-template/setup.md). The design rules behind the structure are in [about-this-template/principles.md](about-this-template/principles.md).

## Expected outcomes

- **Consistent output** across the team, without pasting rules into every chat.
- **Fewer wrong claims**, because every result the assistant quotes comes from proof points, with its source and whether it can be used publicly.
- **Continuity without the bloat**: decisions are remembered where the work is, and the always-read cost doesn't grow.
- **A drive people can find things in**, kept tidy by a weekly audit instead of a clean-up every year.
- **Fast onboarding**: a new teammate, a new project or a new AI tool gets full context on day one.

## About this repo

I designed and ran this structure for the marketing team at UnlikelyAI. This is a blank template rebuilt from it: no company content, rules, names or data are included.
