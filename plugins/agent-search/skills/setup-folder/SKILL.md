---
name: setup-folder
description: Sets up the Agent Search folder with the master resume, tracker and gap questions files. Use when the person says "set up Agent Search", starts Agent Search for the first time, or when another Agent Search skill finds a file missing.
---

# Set up the Agent Search folder

Everything Agent Search knows lives in plain files in the folder the person picked for this task. They own the files and can open them in any app.

## Steps

1. Find where the files live.
   - **Cowork with a folder** (best, and needed for scheduled runs): work in the folder this task was given. Create nothing outside it.
   - **A Claude project or chat with no folder**: look for `master-resume.md`, `tracker.csv` and `gap-questions.md` in the project's files or this chat's attachments. Whenever a skill changes one, give the person the whole updated file to download, and remind them in one line to replace the old copy in the project's files, because you can't save there yourself.
   - If neither is possible, say so in one line and offer to set up in Cowork with a folder.
2. Create each file below only if it doesn't exist yet (in a project with no folder, hand each one over as a file to add to the project). Never overwrite one that does, because it holds the person's own words.
   - `master-resume.md`: copy from `templates/master-resume.md` in this skill's folder.
   - `tracker.csv`: copy from `templates/tracker.csv`. The header row must stay exactly: `Company,Role,Link,ATS,Source,Knockouts,Status,Applied,Follow-up,Fit,Last change,Notes`
   - `gap-questions.md`: copy from `templates/gap-questions.md`.
   - Folders `leads/`, `applications/` and `reviews/`.
3. If you can't read the templates, write the files from the headings in this skill's templates as best you can, and say so.
4. Tell the person in two or three lines what's there, and that the next step is the interview: "Say *start my interview* and I'll ask about your work, one question at a time."

## Folder layout

```
master-resume.md      facts about you, in your words (the source for everything)
tracker.csv           every lead and application, one row each
gap-questions.md      today's questions and your answers
leads/2026-12-16.md   each morning's lead list
applications/<company>-<role>/   resume, letter and call script for one job
reviews/2026-12-18.md each Friday's review
```

## Tracker columns

| Column | What goes in it |
|---|---|
| Company | Employer or shop name |
| Role | Job title as posted, or "Call the shop" for a shop with no posting |
| Link | The employer's own page for the job, or the shop's site |
| ATS | How you apply: Indeed Apply, the company's own form, email, phone, walk-in, union hall, or the system's name (Workday, BambooHR...) |
| Source | Where the lead came from: Indeed, company site, union local, word of mouth, morning leads <date> |
| Knockouts | Must-haves the posting lists that could screen you out: license, OSHA 30, own truck, years, drug test |
| Status | Lead, Drafted, Applied, Called, Interview, Offer, Rejected, Passed |
| Applied | Date you applied or called (YYYY-MM-DD) |
| Follow-up | Date to check back (YYYY-MM-DD), usually 7 days after Applied |
| Fit | 1 to 10, how well it fits what you said you want |
| Last change | Date this row was added or last changed (YYYY-MM-DD). Every skill that touches a row sets it to today |
| Notes | Pay, schedule, job ID for board listings (e.g. "Indeed job 1a2b3c"), anything worth remembering. No people's names |

When you write a row, quote any field that contains a comma, keep every other row exactly as it was, and keep the file's existing line endings.

## The three scheduled tasks

When the person asks how to schedule Agent Search ("show me the schedule prompts"), give these steps. In the Claude app: **Scheduled** in the left sidebar, then **New task**, then **Set up manually**. Pick their Agent Search folder for each one and approval mode **Auto**. The computer has to be awake with the Claude app open when they run.

1. Name `Agent Search: morning leads`, on weekdays, prompt:
   `Run the agent-search morning-leads skill on this folder. Read master-resume.md and tracker.csv, find up to 8 live leads that fit, add them to tracker.csv and write today's list to the leads folder. Don't apply, sign in or contact anyone. Nobody is watching this run, so don't wait for answers.`
2. Name `Agent Search: gap questions`, daily, prompt:
   `Run the agent-search gap-questions skill on this folder. First file any answers I wrote in gap-questions.md into master-resume.md, then add up to 3 new questions for today. Nobody is watching this run, so don't wait for answers.`
3. Name `Agent Search: Friday review`, weekly on Friday, prompt:
   `Run the agent-search weekly-review skill on this folder. Count this week from tracker.csv, list follow-ups that are due, suggest one change for next week, and save it to the reviews folder. Don't contact anyone or delete anything.`
