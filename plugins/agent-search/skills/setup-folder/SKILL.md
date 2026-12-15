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
   - `tracker.csv`: copy from `templates/tracker.csv`. The header row must stay exactly: `Company,Role,Link,ATS,Source,Knockouts,Status,Applied,Follow-up,Fit,Notes`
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
| Notes | Pay, schedule, anything worth remembering. No people's names |

When you write a row, quote any field that contains a comma.
