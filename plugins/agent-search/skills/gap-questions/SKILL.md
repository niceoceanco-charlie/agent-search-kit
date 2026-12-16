---
name: gap-questions
description: Asks a few short questions a day about what the master resume can't answer yet, and files the person's answers into master-resume.md. Use for the daily gap questions scheduled task, when the person says "gap questions", "ask me today's questions", or when they've written answers in gap-questions.md.
---

# Daily gap questions

Each day, ask up to 3 short questions that would make the next application stronger, and file the answers. Small and steady beats a long form.

## Step 1: file answers first

1. Read `gap-questions.md` and `master-resume.md` (setup-folder says where they live).
2. For each question under "Open questions" that has an answer written under it, or that the person answered in this conversation:
   - Write the answer into the right section of `master-resume.md` under "Confirmed by me", in their words, ending with `(confirmed <YYYY-MM-DD>)`.
   - Remove the matching line from "Still unknown". If they answered only part of it, keep the unanswered part there as its own short line.
   - Move the question and answer to "Answered" in `gap-questions.md` with the date.
   - "Skip" moves it to Answered as skipped, and removes the line from "Still unknown" too, with `(skipped <date>)` noted in Answered. Don't ask it again for 30 days.
3. Trim "Answered" entries older than 30 days.

## Step 2: pick today's questions

Keep at most 3 open questions in total: count the ones still unanswered under "Open questions" and only add enough to reach 3. Never add a question that's already open. Pick in this order:

1. Knockouts in `tracker.csv` for rows with Status Lead or Drafted that the master resume can't confirm (for example "Do you have a driver's license?", "Have you used Salesforce?", "3 years in a lead role?").
2. Lines under "Still unknown" in `master-resume.md`.
3. Facts that would make a resume line concrete: a number (people, customers, dollars, time saved, size), a date range, a tool, a result.
4. A draft under "Drafts waiting for me" they haven't said yes to: ask "keep, change or cut?"

Each question is one line, answerable in a few words, about their own work. Never ask about health, family, immigration status, criminal record or age.

If nothing is missing, ask nothing and say so in one line.

## Step 3: post them

1. Add today's questions under "Open questions" in `gap-questions.md`, each as `### <date>: <question>` with an empty line under it for the answer.
2. Show them in the reply, numbered, and end with: "Answer here, or type your answers under each question in gap-questions.md. I'll file them next time."
3. In a project with no folder, hand over the updated `gap-questions.md` and `master-resume.md` files.

## When nobody is there

In a scheduled run, don't wait for answers. Do step 1 with what's already written in the file, then steps 2 and 3, and stop.

## Never

- Never turn a guess into a confirmed fact. Only their own words go under "Confirmed by me".
- Never write another person's name in either file.
