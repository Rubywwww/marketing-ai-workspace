---
name: drive-filing
description: Decides where a new file goes in the marketing folder and what to call it. Use before saving any deliverable, and for the weekly audit of misfiled or misnamed files.
---

# Drive filing

## Where a file goes
1. Is it for a campaign? Save it in 04 Campaigns/YYYY/[campaign folder]. Create the campaign folder if needed, named `YYYY Q[X] [Mon] Type - Name`.
2. Otherwise, match the topic:
   - Brand guidelines, logos, design system: 01 Brand
   - Sales decks, case studies, battlecards, product marketing: 02 Product and Sales
   - Evergreen content, channel plans, content tests: 03 Content
   - Press, awards, speaking: 05 PR and Awards
   - CRM, analytics, website, reports: 06 Ops and Data
   - Templates and team context: 00 Hub (read-only unless told otherwise)
3. Still unsure? Ask. Never create a generic outputs folder.

## What to call it
`project_content-type_v1.ext`
- project: short CamelCase name, e.g. SpringWebinar
- content-type: what it is, e.g. UTMSheet, CopyDoc, Brief
- If the file exists, increment the version: _v2, _v3

## Rules
- Propose any move or rename of an existing file and wait for an OK.
- Never delete. Retired files go to 99 Archive.

## Weekly audit
Run as a scheduled task once a week:
1. List files changed in the last 7 days.
2. Flag files that break the naming pattern or sit in the wrong folder, and any new generic folders.
3. Post one message with each flag and a suggested fix. Move nothing until someone approves.
