# Agent Search

A job search that runs in your own Claude, built for carpenters, woodworkers and crew work.

It builds your master resume by asking you about your work, asks a few small questions a day to fill the gaps, finds live jobs near you each weekday morning, writes a resume, a short letter and a phone script for the jobs you pick, and looks back at your week every Friday.

Everything is plain files in one folder you own. Nothing applies, signs in or contacts anyone for you. You send and you call.

**Start here: [SETUP.md](SETUP.md)** (about 20 minutes).

## What's inside

| Skill | What it does | When |
|---|---|---|
| setup-folder | Makes your master resume, tracker and gap questions files | Once |
| interview | Asks about your trade and work, one question at a time, and writes your master resume | Once, then whenever you want |
| gap-questions | Asks up to 3 short questions a day about what your resume can't answer yet, and files your answers | Every day |
| morning-leads | Finds up to 8 live jobs that fit: contractors, millwork and cabinet shops, scene shops, union locals, Indeed. Skips anything already in your tracker | Weekday mornings |
| draft-application | Writes a one-page resume, a short letter and a call script for a job you pick | When you say "draft 2" |
| weekly-review | Counts your week, lists follow-ups due, suggests one change | Fridays |

## Your folder

```
master-resume.md      facts about you, in your words
tracker.csv           every lead and application (opens in Excel, Numbers or Google Sheets)
gap-questions.md      today's questions; type answers under them
leads/                each morning's list
applications/         resume, letter and call script for each job
reviews/              each Friday's review
```

## What you need

- A paid Claude plan (Pro, Max or higher) for the scheduled tasks.
- The Claude desktop app on a computer that's on and awake in the morning, because the tasks read and write your folder.

## Tell us how it went

This is a beta. After your first week, please fill out the 3-minute survey: **[SURVEY LINK GOES HERE]**

The questions are in [SURVEY.md](SURVEY.md).

## Repo layout

```
.claude-plugin/marketplace.json     lets Claude add this repo as a plugin source
plugins/agent-search/               the plugin: manifest and six skills
templates/                          blank master resume, tracker and gap questions
PROJECT-INSTRUCTIONS.md             paste into a Claude project to use it without Cowork
SETUP.md  SURVEY.md
```
