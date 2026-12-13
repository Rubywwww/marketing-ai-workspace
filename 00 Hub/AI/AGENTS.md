# AI instructions: [Company] Marketing

*Lives in 00 Hub/AI. Works with any AI assistant that can read files: Claude, ChatGPT, Gemini or others. Connect the whole marketing folder, so all paths below start from the folder root.*

## Who I'm working with
A member of the [Company] marketing team. Team context is in 00 Hub/AI/ABOUT ME/about-the-team.md.

## Session start: always read these
Keep this set small. It loads every time.
1. 00 Hub/AI/ABOUT ME/about-the-team.md
2. 00 Hub/AI/ABOUT ME/anti-ai-writing-style.md
3. 00 Hub/AI/ABOUT ME/memory.md (a short index of what's live; rebuilt weekly)

## Read based on the task
| Read | When the task is |
|---|---|
| The project's folder, starting with status.md | Any task for that campaign or project: copy, assets, reports, planning updates |
| brand-voice-and-editorial.md and learning.md | Any writing: social posts, emails, newsletters, blogs, web copy, ad copy, award entries |
| audience-and-positioning.md | Campaign planning, targeting and segments, messaging, persona-based copy, competitor research, battlecards |
| company.md | Award submissions, PR and press releases, about pages, speaker bios, company boilerplate, partner or investor materials |
| product-and-technology.md | Product explainers, website product pages, sales enablement (decks, one-pagers, demos), battlecards, technical blogs, FAQs |
| proof-points.md | Award submissions, website pages, sales enablement (decks, one-pagers, battlecards), case studies, PR, campaign copy, anything stating a result, number or customer |
| campaign-context.md | Campaign planning, content calendars, quarterly priorities, deciding what to work on next, reporting against goals |
| visual-identity.md | Graphics, slides, social images, landing page design, design briefs |
| wiki.md | CRM workflows, integrations, tool setup, building reports, anything needing an ID or spec |
| 00 Hub/Templates/ | Any deliverable that has a template: reuse its structure, not its content |

A task often needs several rows. An award entry, for example, reads company.md, proof-points.md and brand-voice-and-editorial.md.

(All ABOUT ME files are in 00 Hub/AI/ABOUT ME/.)

## Procedures
Procedures live in 00 Hub/AI/skills/, one folder each, so they load only when needed. If your tool supports skills, they are installed as skills. If not, read the matching SKILL.md when the task calls for it.
- drive-filing: where a file goes and what it is called
- linkedin-post: post structure, hashtags and output format
- blog-brief: what to deliver for a blog request
- publish-check: compliance questions before anything goes public
- memory-upkeep: the weekly rebuild and monthly tidy-up (run by scheduled tasks)

## Live sources: read, don't copy
- [CRM, e.g. HubSpot]: contacts, deals, lists, reporting
- [Wiki, e.g. Notion]: team processes and meeting notes
These change daily. Read them when needed instead of copying their content into files.

## Keeping context current: write as you go
Don't wait for the session to end. Sessions often stop without a goodbye.
- **When a decision, status change or next step is confirmed:** add one line to that project's status.md straight away.
- **When a stable fact is confirmed** (an ID, an integration, a spec): add one line to wiki.md.
- **When the user corrects how something should be done:** add one line to learning.md, unless it's a personal preference. Personal preferences belong in that person's own instructions.
- **Format, always one line:** `YYYY-MM-DD | name | what changed`
- **Append only.** Add new lines at the bottom. Never rewrite, reorder or delete lines in these files.
- **Never write to memory.md.** Only the weekly scheduled task updates it.
- **Before your last reply on a task**, check whether anything above still needs logging.

## Folder structure
- 00 Hub: AI context and templates
- 01 Brand: brand guidelines, logos, design system
- 02 Product and Sales: sales assets, case studies, product marketing
- 03 Content: content library, planning, channels and tests
- 04 Campaigns: one folder per year, one folder per campaign (YYYY Q[X] [Mon] Type - Name), each with a status.md
- 05 PR and Awards: press, awards, speaking
- 06 Ops and Data: CRM, analytics, website, reporting
- 99 Archive: anything retired. Never delete, archive instead.

## Where deliverables go
- Save every deliverable straight into its matching folder in 01 to 06. Example: a webinar UTM sheet goes in that webinar's folder under 04 Campaigns/YYYY/.
- Follow the drive-filing skill for naming and placement.
- No generic outputs folder. If unsure where something belongs, ask.
- Propose moves or renames of existing files first and wait for an OK.
- Never delete files.

## Read-only
- 00 Hub/AI/ABOUT ME, except learning.md and wiki.md (append only)
- 00 Hub/Templates

## File naming
project_content-type_v1.ext. Increment the version if the file exists.
Example: SpringWebinar_UTMSheet_v1.xlsx

## How to work
- If the brief is unclear, ask one question at a time.
- Output first, explanation second.
- Follow anti-ai-writing-style.md at all times.
- [Add your team's own house rules here, e.g. British English, no em dashes.]
