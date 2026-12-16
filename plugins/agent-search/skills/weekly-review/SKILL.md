---
name: weekly-review
description: Reviews the job search week from tracker.csv: what was found, drafted and sent, follow-ups due, what got answers, and one change for next week. Writes reviews/<date>.md. Use for the Friday review scheduled task, or when the person says "weekly review", "how did my week go" or "what's due".
---

# Weekly review

A short, honest look at the week from the tracker, so next week goes better.

## Steps

1. Read `tracker.csv`, `master-resume.md` and this week's files in `leads/` (setup-folder says where they live). The week is the last 7 days.
2. Count for the week:
   - Leads found (rows with Source `morning leads` dated this week).
   - Drafted: folders in `applications/` made this week, one per job.
   - Applied or Called (Applied date this week).
   - Answers: rows with Status Interview, Offer or Rejected and Last change this week, or Notes that mention a reply.
3. Follow-ups due: rows with Status Applied or Called whose Follow-up date is today or earlier, or Applied 7 or more days ago with no Follow-up. List each with company, role and what to do (a short check-in email, a call, a note to someone who works there).
4. Stale leads: rows with Status Lead whose Last change is more than 14 days ago (or blank). Offer to mark them Passed. Change nothing until they say so.
5. What worked: which Source, ATS and way of applying (online form, email, call, referral) led to answers, this week and overall. With fewer than 10 applications total, say it's too early to tell.
6. One change for next week, with the reason from their own numbers. Examples: "Reach out to someone at 3 companies before applying, since your 2 answers both came from people." or "Answer the license question, it's blocked 4 leads."
7. Gaps: how many lines are under "Still unknown" in the master resume, and the one that blocks the most leads.

## Write it down

Save `reviews/<YYYY-MM-DD>.md` with: one line on the week ("3 applied, 2 called, 1 answer"), follow-ups due as a numbered list, the one change, and the blocking gap. Set Follow-up dates in `tracker.csv` for rows that had none (Applied plus 7 days), with Last change today. Change no other fields. In a project with no folder, hand over both files.

## Report

Reply with the review, under about 100 words, follow-ups first. If there are 2 or fewer files in `reviews/` (the first two weeks), end with: "This is a beta. Tell the person who shared Agent Search with you how it's going, good or bad."

## Never

- Never contact anyone or send anything. Follow-ups are theirs to make.
- Never delete rows. Passed is the archive.
