# Agent Search

**Your job search, run by your own Claude. For any kind of work.**

## The problem

Looking for a job is a second full-time job. You check the same sites every day. You apply to postings that closed weeks ago. You rewrite your resume for every role. And you lose track of who you applied to and when to follow up.

## The solution

Agent Search hands that grind to your own Claude. It learns your work from your resume, finds real, still-open jobs that fit you every weekday morning, drafts a tailored resume and letter for the ones you pick, and keeps your tracker and follow-ups straight.

You stay in charge. It never applies, signs in or contacts anyone for you. You decide, you send, you call.

## How it works

1. **Give it your resume.** It builds your master resume from it, using only facts you've confirmed.
2. **Answer a few questions a day.** Up to 3 short ones, to fill in what your resume doesn't say.
3. **Get leads every weekday morning.** Up to 8 jobs that fit, each one checked to be still open, each with a fit score.
4. **Say "draft 2".** You get a resume and short letter made for that job. You apply.
5. **Read your Friday review.** What you sent, who to follow up with, and one thing to change next week.

Everything lives in one folder on your computer, as plain files you own.

## Get started

1. On this page, select the green **Code** button, then **Download ZIP**.
2. Unzip it and open **READ THIS FIRST.md**. Setup takes about 20 minutes with your resume handy.

## What's inside

| Skill | What it does | When |
|---|---|---|
| setup-folder | Makes your master resume, tracker and gap questions files | Once |
| master-resume | Reads your resume, builds your master resume from it, and asks the few things a resume doesn't say (roles you want, lowest pay, where you'll work) | Once, then when you have a new resume |
| gap-questions | Asks up to 3 short questions a day about what your resume can't answer yet, and files your answers | Every day |
| morning-leads | Finds up to 8 live jobs that fit: company career pages, hiring systems like Greenhouse and Workday, Indeed, and other places your field hires. Skips anything already in your tracker | Weekday mornings |
| draft-application | Writes a tailored resume and a short letter for a job you pick (plus a call script when the employer hires by phone) | When you say "draft 2" |
| weekly-review | Counts your week, lists follow-ups due, suggests one change | Fridays |

## Your folder

```
master-resume.md      facts about you, from your resume and your answers
tracker.csv           every lead and application (opens in Excel, Numbers or Google Sheets)
gap-questions.md      today's questions; type answers under them
leads/                each morning's list
applications/         resume and letter for each job
reviews/              each Friday's review
```

## What you need

- A paid Claude plan (Pro, Max, Ultra, Team or Enterprise) for the scheduled tasks.
- The Claude desktop app on a computer that's on and awake in the morning, because the tasks read and write your folder.

## Tell us how it went

This is a beta. If something breaks or doesn't make sense, tell the person who shared it with you. We'll check in after your first week.

## Repo layout

```
.claude-plugin/marketplace.json     lets Claude add this repo as a plugin source
plugins/agent-search/               the plugin: manifest and six skills
templates/                          blank master resume, tracker and gap questions
agent-search.zip                    the plugin as one file, for Upload plugin
PROJECT-INSTRUCTIONS.md             paste into a Claude project to use it without Cowork
READ THIS FIRST.md  SURVEY.md
```
